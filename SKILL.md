---
name: video-to-offline-html
description: Builds offline single-page HTML study notes from video links by downloading metadata/media, transcribing, chaptering, generating content-driven SVGs, extracting real frames, and QA rendering. Use when the user asks to convert Bilibili, Douyin, YouTube-like, course, tutorial, or operation-demo videos into structured notes, offline HTML, screenshots, or long image slices.
---

# Video To Offline HTML

## Quick Start

Use this skill when a user gives a video URL and wants a reusable offline learning page, not just a transcript.

Minimum inputs:

- Video URL.
- Output directory.
- Cookie source if the platform needs login, usually Chrome cookies.
- Local transcription backend, preferably `faster-whisper`.
- OpenAI-compatible LLM endpoint and model if semantic chaptering or translation is needed.

Typical command shape:

```powershell
$env:OPENAI_BASE_URL="https://your-compatible-endpoint/v1"
$env:OPENAI_API_KEY="your-key"
$env:OPENAI_MODEL="your-model"
powershell -File .\video_pipeline\run.ps1 -Url "<video-url>" -OutputDir "<output-dir>" -Language zh -WhisperModel large-v3-turbo -CookiesBrowser chrome
```

## Workflow

1. Identify platform and adapter.
   - Bilibili: try `yt-dlp --cookies-from-browser chrome`; fall back to public metadata APIs when cookies fail.
   - Douyin: resolve the video id or `modal_id`, fetch the share/mobile page, parse embedded router data, then download the play URL.
   - Other sites: add a small adapter that returns normalized metadata, media URLs, cover, title, owner, duration, tags, description, and page list when available.

2. Capture complete metadata.
   - Preserve title, creator, multipart/page info, description, tags, cover, duration, source URL, platform id, and raw platform responses.
   - Save raw JSON/HTML beside the final output so failures can be audited.

3. Download media and validate duration.
   - Download best available audio/video.
   - Convert audio to MP3 with `ffmpeg`.
   - Use `ffprobe` to compare MP3 duration with metadata duration.
   - If the difference is over 5 percent, retry once or mark `duration_mismatch`.

4. Transcribe and validate tail coverage.
   - Chinese: use `large-v3-turbo` or the local turbo model with language `zh`.
   - English: use `small.en`, then translate chapter output to Chinese.
   - Check the last transcript segment end time against audio duration; if the gap is over `max(5s, 5 percent)`, retry or mark abnormal.

5. Build natural chapters.
   - Split by the video's own structure, topic turns, demonstrations, examples, and conclusions.
   - Each chapter should contain plain-language problems, traps, steps, conclusions, timestamps, key quotes, and visual anchors.
   - Do not force every chapter into the same rigid template.

6. Generate content-driven SVGs.
   - Flow or operation: steps and path.
   - Concept: relationship or layers.
   - Time change: timeline.
   - Comparison: matrix.
   - Risk or misconception: checklist or decision tree.
   - Data: simple chart.
   - Cause and effect: chain.
   - Every SVG must use real chapter keywords, labels, relations, and arrows. No decorative clones.

7. Extract real frames for UI or operation demos.
   - For each chapter, score candidate frames inside that chapter.
   - Export the chosen frame with `ffmpeg -ss <time> -q:v 1 -frames:v 1`.
   - Name files with stage/topic and second count.

8. Render and QA.
   - Produce a single offline HTML with inline CSS and inline SVG.
   - Keep screenshots and covers as relative files next to the HTML.
   - Run Chrome headless/Playwright to verify images, SVGs, overlap, and blank regions.
   - Capture a full-page PNG, then slice it with `ffmpeg crop` using about 100 px overlap.

## Details

For exact methodology, edge cases, QA checks, and output expectations, read [references/METHODOLOGY.md](references/METHODOLOGY.md).
