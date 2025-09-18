Welcome to the **bridgethegame** project wiki.  
This space is used as a working blog, documenting the journey of building this project, from early ideas to technical execution.

## Let's start, again.

2025-09-18

I’ve been obsessed with turning podcasts into something more useful than just a stream of audio. Take *The Game* podcast. It’s packed with insights, but once an episode is out, the content gets buried. Podbean and other hosts give you transcripts, sometimes even auto-chapters, but they’re flat. No speaker IDs. No way to search across hundreds of episodes. Basically a pile of text.

## My experiment
I’ve tried heavy builds before. TalkTheGame, AskTheGame, ReadTheGame. Each one taught me something, but they were complex and challenging to keep alive. This time I’m stripping it down. The idea is simple: bridge [Podbean]https://www.podbean.com/ to [Weaviate](https://weaviate.io/). That’s it. Podbean is where the podcast lives, Weaviate is where the knowledge base grows. In between, APIs do the heavy lifting.

## Technical details
Here’s the pipeline I’m testing:

1. Podbean will be the source of truth. I’ll replicate *The Game* archive there, even if it’s private and just for testing. Same titles, descriptions, and dates as Spotify and Apple. Audio files re-hosted so it feels real.
2. [Inngest](https://www.inngest.com/) is the orchestrator. It listens for new episodes and runs the workflow.
3. [Deepgram](https://deepgram.com/) handles transcription with timestamps. [Pyannote](https://www.pyannote.ai/) API adds diarization and speaker IDs.  
4. I merge Podbean metadata with these outputs. Not as files, but as objects passed through Inngest.  
5. Weaviate Cloud stores everything. It handles embeddings and gives me hybrid search out of the box.

It’s all APIs. No hosting Pyannote on my own GPU. No hand-rolled embedding pipelines. No extra JSON files unless I want a backup.

## What this enables
Imagine typing “what did Alex say about pricing ladders” and instantly finding the clip across 900+ episodes and or filtering by a guest and topic at the same time. That’s the point. Not just a transcript you read, but a searchable memory of the whole show.

## Next steps
Step one is replication. I’ll upload or import 10–12 episodes into Podbean, keep it private, and check the metadata so it's exactly like https://feeds.captivate.fm/the-game-alex-hormozi/. Once that’s replace, I’ll run a single episode through the full pipeline: Podbean → Deepgram → Pyannote → Weaviate. If that works, scaling is easy.

## Personal impact
For me, this is about finally listening smarter. I don’t just want to *hear* The Game. I want to *use* it. I want to search, recall, and connect ideas across time. That’s why this project exists.