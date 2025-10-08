_October 9, 2025_

I’ve been away from home for a week or two. After three years of travelling across Canada and the USA in an RV with my wife and child, we finally settled in Alberta. The move was overwhelming: I lost momentum on the project, didn’t have my Starlink internet, had to wait days for the technician, bought furniture, unpacked boxes, and did the whole nine yards. But now that I’m back in a routine, I can finally focus and make real progress on this project.

## Diarization

All right. Where were we? Diarization, meaning we add beautiful transcripts, but we had no idea **who** was speaking.

Sure, Deepgram gives`SPEAKER_0` and `SPEAKER_1` labels. But which one is Alex Hormozi? Which one's the guest?

Enter [Plan 4: Pyannote](docs/PRD/bridgethegame_plan4_Diarization.md)

However, first let's discuss the cost. To run this experiment, I needed two services:

1. **Podbean Unlimited Audio Monthly Plan**: $20/month CAD (required to import the entire The Game podcast archive)
2. **Pyannote Developer package**: $19/month USD (for speaker diarization API — I downgraded after discovering this tier meets my needs)

Total during this experiment: **$20 CAD + $19 USD per month**. I didn’t want to run these services locally. The primary objective was to maintain a minimal infrastructure and run everything through Inngest.

However, I have **15 days until the next billing cycle** and would love to complete it before then.

So, I'll need to move fast, validate the approach, process the entire archive, and decide if this is worth keeping before I'm on the hook for another month.

No pressure.

Oh, wait, I lied. There's also **Deepgram** for transcription. However, I'm in their startup program, which provided me with $1,000 in credits this summer. I've got $665 left, so I'm still good there.

## First Attempt: The Naive Approach I started with 2 weeks ago.

The plan seemed straightforward:

1. Send audio to Pyannote API
2. Get back speaker segments (start/end times + speaker IDs)
3. Match them to my speaker registry
4. Label the transcript
5. Done!

### Setting Up the Voice Profile

But before any of that could work, I needed to set up the speaker registry. This is the part where Pyannote learns what Alex Hormozi's voice sounds like.

1. I grabbed 3 audio clips of Alex speaking from different episodes (each roughly 3–4 minutes long) and uploaded them to S3.
2. Create the registry config at [config/speaker-registry.json](https://github.com/bmeunier/bridgethegame/blob/main/config/speaker-registry.json)
3. **Run the [enrollment script](https://github.com/bmeunier/bridgethegame/blob/main/scripts/setup_speaker_registry.ts)**: This script does the magic:
   - Generates signed URLs for the S3 audio files (so Pyannote can access them)
   - Sends each sample to Pyannote's voiceprint API
   - Creates a voice profile using their high-precision setting (`precision-2`)
   - Stores the resulting voiceprint back in S3 at `voiceprints/profiles/{referenceId}.json`
   - Updates the registry with the actual Pyannote reference ID

   ```bash
   npm run setup:speakers
   ```

The voiceprint is essentially a mathematical representation of Alex's voice characteristics. Once that's stored, the diarization pipeline can compare any unknown speaker segment against this voiceprint to identify if it's Alex speaking.

Built the Inngest function. Wired up the Pyannote API client. Hit run.

And... it worked! Kind of.

The diarization came back. Speaker identification ran. But when I looked at the results, **every single segment** was being identified separately. For a 2-hour episode with 800 segments, I was making **800 API calls to Pyannote**.

It was **slow** (took 15 minutes), **expensive** (burning through API credits) and **unnecessary** (the same speaker appears in dozens of consecutive segments)

I needed a better approach.

## Iteration on the Cluster-Level Identification

Instead of identifying each segment individually, I could:

1. **Group segments by speaker key** (`SPEAKER_0`, `SPEAKER_1`, etc.)
2. **Pick one representative clip per cluster** (I chose the middle segment)
3. **Identify just that clip** against all registry entries
4. **Apply the result to all segments in that cluster**

This reduced 800 API calls down to... 2.

Much better.

Then Codex refactored the function to cluster first. The clustering logic groups all segments by speaker ID ([src/lib/pyannote.ts:401-427](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/pyannote.ts#L401-L427)), then picks a representative segment from the middle of each cluster for identification.

Reran it. Success! Alex was correctly identified in his segments. Guests were left as generic labels. Confidence scores looked good.

But then...

## Episode GUID Hell

Tried running the pipeline on a different episode and got a cryptic error:

```
Error: Episode not found: XWPJS196C945
```

Wait, what? That episode definitely exists.

Turns out Podbean has two ways to identify episodes:
- **Episode ID** (the number you see in the URL)
- **Episode GUID** (a UUID-like string used in RSS feeds)

My trigger script was using GUIDs. My Podbean client was expecting numeric IDs. They weren't talking to each other.

Spent an hour debugging before I realized I needed to add GUID resolution. The fix detects GUID format and resolves it to a numeric ID by searching through the episode list ([src/lib/podbean.ts:165-255](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/podbean.ts#L165-L255)).

Fixed it. Moved on.

## The Big One: Inngest Says "Your Output Is Too Large"

Here's things got frustrating.

I tested the pipeline on a short 30-minute episode. Worked great.

Tried a 1-hour episode. Also fine.

Then I stress-tested the episode "Day 1 From My $105M Book Launch | Ep 952" as it a 6.7-hour episode.

And Inngest threw this error:

```
Error: step output size is greater than the limit
```

What?

It turns out that Inngest has size limits on what you can return from `step.run()`. In my current dev setup (October 2025), the effective cap is roughly ~32KB. This appears to be version-specific and configurable in newer SDK/dev-server combinations. I didn’t know that at first — I’ll look into the configuration details. And I was returning:

- Full diarization results (1,000+ segments)
- Complete speaker maps
- Near-miss arrays
- Enriched transcripts (2,847 utterances)

Total payload: **1.4 MB**.

No wonder it was choking.

### Attempt 1: Just Save to S3

The first fix seemed obvious: save everything to S3 immediately and return only the metadata.

```typescript
const diarizationResult = await step.run("pyannote-diarization", async () => {
  const result = await diarize(audio_url, apiKey);

  // Save to S3
  const key = `diarization/${episode_id}/raw.json`;
  await storage.saveJson(key, result);

  // Return only metadata
  return { key, segments_count: result.segments.length };
});
```

Deployed it. Reran the stress test.

Still failed. Different step this time: `cluster-speaker-identification`.

Why? Because I was still storing large objects in **closure variables** and then processing them in later steps. Inngest was serializing those variables between steps, hitting the size limit again.

### Attempt 2: S3-First Pattern

Okay, clearly I needed to go harder on the "everything in S3" approach.

New rule: **Every step rehydrates data from S3. No closure variables for large objects.**

```typescript
// Step 2: Save diarization, return only key
const diarizationResult = await step.run("pyannote-diarization", async () => {
  const result = await diarize(audio_url, apiKey);
  const key = keys.diarizationRaw(episode_id);
  await storage.saveJson(key, result);

  return safeStepOutput({ episode_id, storage_key: key, segments_count: result.segments.length }, "pyannote-diarization");
});

// Step 3: Load from S3, process, save back
const identificationResult = await step.run("cluster-speaker-identification", async () => {
  // Rehydrate from S3
  const diarization = await storage.loadJson(diarizationResult.storage_key);
  const registry = await getSpeakerRegistry(podcast_id);

  // Process
  const speakerMap = await identifySpeakers(diarization, registry);

  // Save results to S3
  const mapKey = keys.speakerMap(episode_id);
  await storage.saveJson(mapKey, speakerMap);

  // Return only metadata
  return safeStepOutput({ episode_id, identified_count: Object.keys(speakerMap).length }, "cluster-speaker-identification");
});
```

Better. But I wanted to make sure this **never happened again**.

### The Nuclear Option: Size Validation Helper

I created a helper function that enforces a 4KB limit on all step outputs ([src/lib/safe_step_output.ts:70-117](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/safe_step_output.ts#L70-L117)):

```typescript
const MAX_STEP_OUTPUT_SIZE = 4 * 1024; // 4KB conservative limit

export function enforceStepOutputLimit<T>(data: T, stepName: string): T {
  const serialized = JSON.stringify(data);
  const sizeBytes = new TextEncoder().encode(serialized).length;

  if (sizeBytes > MAX_STEP_OUTPUT_SIZE) {
    const sizeMB = (sizeBytes / (1024 * 1024)).toFixed(2);
    const limitKB = (MAX_STEP_OUTPUT_SIZE / 1024).toFixed(0);
    throw new Error(
      `Step "${stepName}" output too large: ${sizeMB}MB exceeds ${limitKB}KB limit. ` +
      `Store large data in S3 and return only metadata.`
    );
  }

  return data;
}
```

Wrapped every single step returns with this. If I ever try to return something huge, it'll blow up immediately in development instead of mysteriously failing in production.

Reran the stress test.

**It worked.**

All step outputs under 200 bytes. Episode completed successfully. Enriched transcript saved to S3.

## The Retry Problem I Didn't Know I Had

At this point, I thought I was done. The pipeline works and the stress tests pass.

Then I asked ChatGPT to review the code with a fresh perspective and identify the main weakness. It discovered that if a step retries, there could be an issue. Inngest automatically retries failed steps, but my code was written with the assumption that steps only run once.

```typescript
// Step 1
let registry = await getSpeakerRegistry(podcast_id);

// Step 2 (might retry!)
let diarization = await diarize(audio_url, apiKey);

// Step 3 uses closure variable `diarization`
// But if Step 3 retries, `diarization` might be undefined!
const enriched = enrichTranscript(transcript, diarization, speakerMap);
```

If the transcription failed and was retried, it would reload from a checkpoint **before** `diarization` was set. The variable would be `undefined`. The enrichment would crash with a null reference error.

The fix: make every step **completely stateless**. Each step should:

1. Load everything it needs from S3
2. Do its work
3. Save results back to S3
4. Return only metadata

No relying on closure variables. No hidden state.

I also created guard utilities to prevent null/undefined crashes ([src/lib/guards.ts:8-115](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/guards.ts#L8-L115)). These helpers like `ensureObject()`, `ensureArray()`, and `isDefined()` validate that data loaded from S3 is actually there before using it.

Refactored all the steps with Codex. Added comprehensive logging. Tested retries manually by killing steps mid-execution.

Everything survived.

## Testing: Trust But Verify

By this point, I knew from previous experiences with Claude Code that requesting it to test something would only test the recently developed parts, not the entire pipeline. I also felt the tests weren't thorough enough.

I asked ChatGPT to write a more comprehensive and stronger test suite, covering the specific issues I had encountered (step output sizes, retry safety, extreme edge cases). Then, I asked Claude Code to create the scripts.

### Unit/Integration Tests (Jest)

These are automated tests you run with `npm test`. They mock scenarios and validate specific behaviors:

1. **[Step Output Size Tests](https://github.com/bmeunier/bridgethegame/blob/main/tests/inngest-step-output.test.ts)** - Validates that all step outputs with 1,000+ segments stay under the 4KB limit
2. **[Retry Safety Tests](https://github.com/bmeunier/bridgethegame/blob/main/tests/diarization-retry.test.ts)** - Simulates Inngest retries by clearing closure variables and verifying steps can reload from S3 without crashing
3. **[Torture Tests](https://github.com/bmeunier/bridgethegame/blob/main/tests/s3-first-torture.test.ts)** - Throws massive datasets (6,000 segments, 8,000 utterances, 12 speakers) at the pipeline to ensure step outputs stay under 200 bytes
4. **[Live Inngest Tests](https://github.com/bmeunier/bridgethegame/blob/main/tests/live-fix-proof.test.ts)** - Actually triggers the function through Inngest's HTTP API and verifies no step output errors occur

### End-to-End Pipeline Test (Manual)

This is a separate script that triggers the **real pipeline** with a real episode and monitors it until completion:

**[test_pipeline_end_to_end.ts](https://github.com/bmeunier/bridgethegame/blob/main/scripts/test_pipeline_end_to_end.ts)** - Sends an actual Inngest event, polls the dev server for run status, and verifies the enriched.json exists in S3 with valid segments.

```bash
npx tsx scripts/test_pipeline_end_to_end.ts <episode_id>
```

This was critical because the Jest tests could pass, but the real pipeline could still fail due to API quirks, timing issues, or data I hadn't anticipated.

All tests passed. Finally felt confident shipping this.

## Forgot About Deepgram Fallback

One more thing I almost missed.

Pyannote is great, but it's an external API. What if:
- It's down
- It rate-limits us
- It returns an error

The transcription step already has Deepgram's basic speaker labels as a "sidecar" in the raw transcript. I can fall back to those.

Added fallback logic in [diarize_episode.ts:129-165](https://github.com/bmeunier/bridgethegame/blob/main/src/inngest/functions/diarize_episode.ts#L129-L165). Now the pipeline is resilient. If Pyannote fails, we degrade gracefully instead of crashing.

## What I Shipped

After all that, here's what the final pipeline does:

1. **Load speaker registry** from S3 (configured per podcast)
2. **Call Pyannote API** for precision diarization (with Deepgram fallback)
3. **Cluster segments** by speaker to reduce API calls
4. **Identify speakers** using voiceprints (one call per cluster)
5. **Enrich transcript** by merging speaker IDs with word-level timestamps
6. **Save everything to S3**:
   - `diarization/<episode>/diarization_raw.json`
   - `diarization/<episode>/speaker_map.json`
   - `diarization/<episode>/near_misses.json` (for debugging confidence scores)
   - `diarization/<episode>/enriched_transcript.json`
   - `diarization/<episode>/audit.json`
7. **Created [RUNBOOK.md](RUNBOOK.md)** ... and also asked Claude Code to write a complete operational guide (prerequisites, setup, troubleshooting) so I could run it myself without asking it.

All Inngest step outputs: **<200 bytes each**.

Supported episode lengths: **30 minutes to 12+ hours**.

Retry-safe: **Yes**.

Fallback strategy: **Yes**.

Tests passing: **All of them**.

What's next? **I’m diving into Weaviate** — learning the basics, data modeling, and how to wire it to this pipeline for semantic search.