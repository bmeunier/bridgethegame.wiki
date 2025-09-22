_September 22, 2025_

I had some unfinished business when I did the [Step 3 - Deepgram Transcription, Sidecars, and Pipeline Confidence](https://github.com/bmeunier/bridgethegame/wiki/Deepgram-Transcription,-Sidecars,-and-Pipeline-Confidence) as the pipeline hit a wall with Inngest’s `output_too_large` limit on long episodes. That led to [Step 3.5 – Raw Transcript Offloading](https://github.com/bmeunier/bridgethegame/docs/PRD/bridgethegame_plan3_5RawTranscriptOffloading.md), a refinement where the raw Deepgram response is written straight to S3 and only lightweight metadata flows through Inngest.

## What Changed
- **No more `output_too_large`** – transcripts of any length are safe.  
- **S3-first architecture** – raw payload → S3, normalized transcript → S3, Inngest just passes pointers + metadata.  
- **Resilience** – raw payloads are preserved even if parsing fails, so retries can recover without new API calls.  
- **Speaker data preserved** – Deepgram’s 118 speaker segments remain intact in the sidecar, canonical fields stay null for pyannote.  

## Stress Test Results
- The 6.7h episode)Money Model launch? Cache hit, instant success!
- A small 16m episode for a fresh transcription ... well, all validations passed.  
- Both raw (2.38 MB) and normalized (556 KB) transcripts confirmed in S3.  
- Inngest payloads reduced to KB size.  

With Plan 3.5 in place, the transcription pipeline is usable. It can process short, long, and extreme episodes without breaking, and it’s fully prepared for **Step 4: pyannote diarization**.  

👉 Original post: [Deepgram Transcription, Sidecars, and Pipeline Confidence](https://github.com/bmeunier/bridgethegame/wiki/Deepgram-Transcription,-Sidecars,-and-Pipeline-Confidence)
