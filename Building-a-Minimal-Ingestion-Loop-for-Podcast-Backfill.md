_September 19, 2025_

Last time, I discussed my [first guess: manual backfill](https://github.com/bmeunier/bridgethegame/wiki/First-Guess:-Manual-Backfill). I simplified the problem to its core while exploring [Inngest](https://www.inngest.com/), which involved taking an episode of *The Game* podcast that I had migrated from Podbean previously and processing it through a pipeline.

This phase was about: Can I trigger an event, have Inngest orchestrate it, fetch real episode data from Podbean, and see a clean log at the end?

The answer is yes.

I wrote a CLI script to trigger events in Inngest. Each event carries an `episode_id`, plus flags like `mode` (backfill, realtime, or manual).

Inngest listens for `episode/requested` events and calls a TypeScript function. That function validates the ID, fetches metadata from Podbean, and logs success.

Here’s what I saw in the logs when I ran it with episode WRQZ7196C943:

```json
{
  "scope": "ingest_episode",
  "status": "metadata_fetched",
  "episode_id": "WRQZ7196C943",
  "title": "Day 1 From My $105M Book Launch | Ep 952",
  "duration": 24150
}
```

Seeing that show up in the Inngest dashboard was the proof I needed.

<img alt="SCR-20250919-hqjx-2" src="https://github.com/user-attachments/assets/3324dbe9-8560-424c-8a23-4447d27f3518" />

## The technical bits
- **OAuth tokens**: Podbean requires refreshable tokens. I added a client credentials flow so the system can continue to function without manual intervention.
- **Validation**: I reject bad episode IDs before they even hit the API and log 404s cleanly if an ID doesn’t exist.
- **Retries**: Inngest makes it easy to retry when Podbean is slow or throws errors.
- **Rate limiting**: For large backfills, I added minor delays so Podbean doesn’t block me.

## The Inngest “magic”

Running all of this inside the Inngest dev server on my laptop feels almost magical. From what I understand, it replicates what the production app would do but entirely locally. I can see every event and every log without touching the cloud. And it just works.

That means once the pipeline is fully built, moving it into production will be simple. For me, that’s wonderful. This is my first project in Inngest, and having such a smooth local-to-production process makes me feel like I can actually build something real without struggling with the infrastructure, as I vibe-code this.

## What this enables

Now I can reliably ingest *any* episode from the archive in Podbean. That alone is a big deal: instead of staring at a giant architecture diagram and wondering if it’ll ever run, I’ve got a living foundation.

More concretely:
- I can pick any Alex Hormozi episode and pull structured metadata.
- I can run backfills without hammering Podbean.
- I can debug in Inngest’s local dashboard, where every event and log shows up clearly.

## What’s next
The next step is transcription with Deepgram. That’s when the words themselves get captured and chunked into searchable units. After that, speaker diarization is performed with Pyannote, followed by Weaviate for semantic search.

The trigger system isn’t flashy, but it’s solid.