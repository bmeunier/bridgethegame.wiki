_September 18, 2025_

So here’s my first guess. I’m starting with manual backfill. Why? Because every podcast has a past. If you only capture new episodes, you miss the real treasure: the backlog of hundreds of hours of audio that already exist. I want to do this with all the episodes I migrated over to [bridgethegame.podbean.com](https://bridgethegame.podbean.com/).  

The idea is simple. I want to run a script, pick one or multiple episodes, and send them into my pipeline. In practice, that means wiring up Inngest, pulling metadata from Podbean, and just logging it. That’s all. No transcription, no diarization yet. Just proving I can catch the ball from Podbean and see it land inside my system.  

It sounds tiny, and it is. But it matters, because I know nothing about Inngest yet. I don’t know if the learning curve will be steep or smooth. So I shrunk the problem down to: Trigger → Inngest → Podbean API → Log. If that loop runs, I’ll see it in the Inngest dashboard, and that’s my success signal.  

I’ve added a few guardrails even at this early stage. Stuff like handling Podbean’s OAuth tokens, validating episode IDs, and letting Inngest retry if Podbean has a bad day. Nothing heavy, just enough to keep it from being brittle.  

If you want to peek under the hood, I wrote up the plan here: [bridgethegame_plan2Backfill.md](https://github.com/bmeunier/bridgethegame/blob/main/docs/PRD/bridgethegame_plan2Backfill.md). It’s what I’ll use to prompt Claude Code when I start scaffolding the actual functions.  

Do you think it will work? I think so. However, this is still a guess, and making guesses is how I learn. I’m not trying to over-engineer. I just want to see something alive, even if it’s small.  

If it does work, then the next steps are clear: add Deepgram transcription, then build up from there.  