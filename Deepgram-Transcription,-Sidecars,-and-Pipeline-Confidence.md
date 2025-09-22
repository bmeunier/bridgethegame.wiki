_September 22, 2025_

So, I'm not quite there yet, but I'm nearing the end of the **Deepgram Transcription Service**. I'm working on integrating Deepgram for word-level transcription, building the JSON scaffolding for diarization, and ensuring everything flows smoothly end-to-end through Inngest.

Here are some key references to get you oriented:

- [Plan 3 PRD](https://github.com/bmeunier/bridgethegame/blob/main/docs/PRD/bridgethegame_plan3Transcription.md)  
- [Start Prompt for Step 3](https://github.com/bmeunier/bridgethegame/blob/main/docs/PROMPTS/codex_review_prompt_step3.md)  

Why choose Deepgram, by the way? I wanted high-quality transcripts with word-level timestamps. I know Deepgram well enough; it's an excellent and reliable service. I rarely encounter issues integrating Deepgram, as it's always very smooth. So, there are no major challenges here.

## What I Built

- **Integrated Deepgram transcription** into the Inngest pipeline ([transcribe_episode.ts](https://github.com/bmeunier/bridgethegame/blob/main/src/inngest/functions/transcribe_episode.ts)) - episodes now get full word-level transcripts with timestamps
- **Created a two-tier storage system**: Raw Deepgram responses go to S3 as `raw_transcript.json`, normalized transcripts as `transcript.json`
- **Built transcript normalization** ([deepgram.ts](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/deepgram.ts)): Deepgram's complex nested JSON gets transformed into a clean, flat structure with words, utterances, and paragraphs
- **Implemented force-reprocessing**: The pipeline can now bypass cache when needed for testing or updates
- **Added comprehensive logging**: Every step logs its progress for debugging long-running transcriptions

## Pipeline Iterations and Improvements

- **Health checks** now really fail ([test_inngest_pipeline.ts](https://github.com/bmeunier/bridgethegame/blob/main/scripts/test_inngest_pipeline.ts)) — no more false ✅ when services are down.
- **Performance fix** in [deepgram.ts](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/deepgram.ts): replaced an O(n²) word-mapping loop with an O(n) timestamp map + forward cursor. Long episodes now scale.
- **Event consistency** in [transcribe_episode.ts](https://github.com/bmeunier/bridgethegame/blob/main/src/inngest/functions/transcribe_episode.ts): cached transcripts still emit `episode.transcript.completed`, keeping downstream
  automation in sync.
- **Data integrity**: added rollback around S3 saves ([storage.ts](https://github.com/bmeunier/bridgethegame/blob/main/src/lib/storage.ts) for the new `deleteObject` method).


## Deepgram Speaker Sidecar

At some point, I almost dropped Deepgram’s own speaker labels completely until I realized: why throw away useful metadata? So I added them back in as a **sidecar** (`deepgram_speakers`) in the same transcript file. Canonical `speaker` fields stay `null` (for pyannote to fill later), but I now keep Deepgram’s diarization for **confidence checks and debugging**. I created an "addendum" to my PRD: [bridgethegame_plan3TranscriptionPreservDeepGramDiarizationSpeakers.md](https://github.com/bmeunier/bridgethegame/blob/main/docs/PRD/bridgethegame_plan3TranscriptionPreservDeepGramDiarizationSpekers.md) and quickly rewrote a couple of things to handle it.

([check_raw_transcript.ts](https://github.com/bmeunier/bridgethegame/blob/main/scripts/check_raw_transcript.ts)): now shows `deepgram_speakers` segments (`dg-0`, `dg-1`), while canonical fields stay clean.

Some debugging happened, like when my pipeline showed “⚠️ No deepgram_speakers sidecar field.” It turns out I was just reusing cached transcripts created *before* diarization was enabled. Once I added `deleteObject` to the storage client and reprocessed, the sidecar field appeared with 118 segments. Debug script here: [scripts/debug_diarization.ts](https://github.com/bmeunier/bridgethegame/blob/main/scripts/debug_diarization.ts).

For podcast search, knowing who’s talking is just as important as what’s being said. After I'm done with transcription, pyannote Precision-2 will identify voiceprints — so yes, I’ll know when it’s Alex Hormozi speaking. But by keeping Deepgram’s diarization as a sidecar, I’ve got a second opinion in the transcript file. Agreement = confidence. Disagreement = a flag to investigate.

## Critic Forge Process  

I like doing a critique forge, and now I did it with Codex right in Visual Studio Code along Claude Caude. So I asked Codex to review what we did in this step; here is the prompt: [Codex review prompt](https://github.com/bmeunier/bridgethegame/blob/main/docs/PROMPTS/codex_review_prompt_step3.md). Then Codex analyzed the code and was eager to fix it, but I preferred asking Codex to produce an [actionable plan](https://github.com/bmeunier/bridgethegame/blob/main/docs/PROMPTS/addendum_prompt_claude_code_step3.md). I handed off the plan to Claude Code, who implemented the necessary improvements.

This iterative review and implementation cycle helped catch subtle issues and optimize the pipeline effectively.

## ... I'm close, but not quite there.

Thanks to Alex Hormozi for dropping a 6–7 hour episode around the launch of The Money Model Book ... it gave me the perfect torture test. My current architecture breaks at the data return/serialization layer.

The full Deepgram transcript JSON became too large. It includes every word, utterance, paragraph, plus the raw Deepgram response. For a typical episode, that's just a few MB, but I stress-tested with a 6–7 hour episode, and the envelope expanded into tens of MB. Inngest was trying to serialize all of that into the step output, which caused the output_too_large error.

### What I Already Fixed

In the **parse-transcript** step (where we normalize and store the transcript), I:

- **Pushed the full transcript to S3** as both raw and normalized JSON files
- **Return only lightweight summary** (word count, utterance count, duration) back to Inngest
- **Added rollback logic** to prevent partial S3 saves if something fails

This worked! The parse-transcript step no longer fails with `output_too_large`.

### What Still Needs Fixing

However, the pipeline still breaks at the **deepgram-transcribe** step (the actual Deepgram API call). The Deepgram API successfully transcribes the 6.7-hour episode (78,021 words!), but when the deepgram-transcribe step tries to return that massive response object to Inngest, it triggers `output_too_large` before we even reach the parse-transcript step.

The remaining fix needed:

1. **The deepgram-transcribe step should also save directly to S3** immediately after getting the Deepgram response
2. **Return only metadata** (request_id, duration, word_count) to Inngest
3. **Pass the S3 path to the parse-transcript step** instead of the full response object

So in short: I fixed the parse-transcript bottleneck, but the deepgram-transcribe step has the same problem and needs the same treatment.

See you soon.