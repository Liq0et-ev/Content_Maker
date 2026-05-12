# Content Maker — YouTube Shorts Automation Pipeline

> A modular Python toolkit for automatically producing YouTube Shorts:
> slice raw footage → adjust length → burn subtitles → add music → export.

---

## Pipeline Architecture

```mermaid
flowchart TD
    A([🎬 Raw Video\nLong-form footage]) --> B

    subgraph PHASE2["📐 Phase 2 — Clip Preparation"]
        B["🔪 Clip Slicer\nOne_Minute_Videos"]
        C["📏 Length Adjuster\n⚠️ To Build"]
        B --> C
    end

    subgraph PHASE3["✨ Phase 3 — Enhancement"]
        D["💬 Auto-Subtitles\nSecond_Try_For_YouTube_videos"]
        E["🎵 Background Music\nBackground_Audio"]
        F["🎼 Music Generator\n⚠️ To Build"]
    end

    subgraph PHASE4["🚀 Phase 4 — Output"]
        G["🎥 Final Video\nSubtitled + Music MP4"]
        H["📄 SRT File\nFor YouTube Captions"]
        I["☁️ YouTube Upload\n⚠️ Optional / To Build"]
    end

    C --> D
    C --> E
    F --> E
    D --> G
    E --> G
    D --> H
    G --> I

    ORCH["🧩 Master Orchestrator\n⚠️ To Build\nChains all steps automatically"] -.->|coordinates| PHASE2
    ORCH -.->|coordinates| PHASE3
    ORCH -.->|coordinates| PHASE4

    style B fill:#1a7f4b,color:#fff,stroke:#145c36
    style D fill:#1a7f4b,color:#fff,stroke:#145c36
    style E fill:#1a7f4b,color:#fff,stroke:#145c36
    style C fill:#b94a00,color:#fff,stroke:#8a3600,stroke-dasharray:5 3
    style F fill:#b94a00,color:#fff,stroke:#8a3600,stroke-dasharray:5 3
    style ORCH fill:#b94a00,color:#fff,stroke:#8a3600,stroke-dasharray:5 3
    style I fill:#b94a00,color:#fff,stroke:#8a3600,stroke-dasharray:5 3
```

---

## Repository Map

| # | Repository | Purpose | Status |
|---|-----------|---------|--------|
| 1 | [One_Minute_Videos](https://github.com/Liq0et-ev/One_Minute_Videos) | Slices long videos into 45–120s Shorts clips | ✅ Done |
| 2 | [Second_Try_For_YouTube_videos](https://github.com/Liq0et-ev/Second_Try_For_YouTube_videos) | Auto-subtitles with Whisper + animated word highlight | ✅ Done |
| 3 | [Background_Audio](https://github.com/Liq0et-ev/Background_Audio) | Mixes background music tracks over video | ✅ Done |
| 4 | [Content_Maker](https://github.com/Liq0et-ev/Content_Maker) | Master orchestrator — ties all tools together | 🔨 This repo |

---

## What Each Tool Does

### ✅ [One_Minute_Videos](https://github.com/Liq0et-ev/One_Minute_Videos) — Clip Slicer

Takes any long-form video and cuts it into sequential clips of **random length (45–120 seconds)**. No gaps, no overlaps — every second of the source is preserved. Uses FFmpeg stream-copy so there is no re-encoding and no quality loss.

```
lecture.mp4 (45 min)  →  lecture_part_001.mp4 (67s)
                          lecture_part_002.mp4 (103s)
                          lecture_part_003.mp4 (51s)  ...
```

- Batch or single-file mode
- Interactive numbered menu or `--case all` CLI flag
- `--min` / `--max` flags to control clip length
- No pip dependencies — pure Python + FFmpeg

---

### ✅ [Second_Try_For_YouTube_videos](https://github.com/Liq0et-ev/Second_Try_For_YouTube_videos) — Auto-Subtitles

Transcribes speech using **OpenAI Whisper** (runs locally) and burns animated subtitles directly into the video. Also produces an **.srt file** you can upload to YouTube for native captions.

Key features:
- Word-level timestamps with **highlight animation** (active word turns gold)
- Supports **English and Russian** (`LANGUAGE = "en"` / `"ru"` / `None` for auto)
- Five built-in **brand kit presets**: `viral_yellow`, `neon_blue`, `fire_red`, `minimal_white`, `gradient_purple`
- Configurable font, outline, position, and background color
- Whisper model is swappable: `tiny` (fast) → `large` (most accurate)

```
[1/4] Transcribing audio       — Whisper, word timestamps
[2/4] Checking audio quality   — flags unclear sections
[3/4] Transcript preview       — verify before rendering
[4/4] Rendering video          — burns subtitles frame-by-frame
```

---

### ✅ [Background_Audio](https://github.com/Liq0et-ev/Background_Audio) — Music Mixer

Layers background music tracks over any video file. Supports single-file and batch modes. Audio tracks are chained randomly to fill the full video duration, then mixed at a configurable volume.

Key features:
- **Cycling assignment** in batch mode: if you have 3 tracks and 5 videos, tracks loop A → B → C → A → B
- `KEEP_ORIGINAL_AUDIO = True/False` to mix or replace the original audio
- Can be imported as a Python module into other scripts
- Supports `.mp3` / `.wav` audio and all common video formats

---

## What Still Needs to Be Built

### ⚠️ Length Adjuster *(small utility)*

After slicing, some clips may be too short (< 15s, which YouTube treats as ineligible for Shorts) or slightly too long. This tool would:
- Pad short clips by freezing the last frame or looping a section
- Hard-trim clips that exceed the target max

**Effort:** ~1 day

---

### ⚠️ Music Generator *(optional, AI-powered)*

Instead of relying on pre-made audio files in a folder, this module would generate background music on demand using an AI model:

| Option | Type | Notes |
|--------|------|-------|
| [MusicGen](https://github.com/facebookresearch/audiocraft) | Local, free | Facebook/Meta model, runs on GPU |
| [Suno API](https://suno.com) | Cloud, paid | High quality, simple API |
| [Udio API](https://udio.com) | Cloud, paid | Alternative to Suno |

Inputs would be mood, genre, and duration. Output feeds directly into Background_Audio.

**Effort:** ~1 week

---

### ⚠️ Master Orchestrator *(this repo's main goal)*

A single `run.py` script that runs the full pipeline end-to-end:

```
python run.py --input /raw_videos --output /final --lang en --brand viral_yellow
```

Internally it would call each module in order:

```
1. One_Minute_Videos  →  slice into clips
2. Length Adjuster    →  normalize durations
3. Second_Try         →  transcribe + burn subtitles
4. Background_Audio   →  mix in background music
5. Export             →  final .mp4 + .srt per clip
```

**Effort:** ~2 days once the other pieces exist

---

### ⚠️ YouTube Auto-Upload *(optional)*

Automatic upload via the [YouTube Data API v3](https://developers.google.com/youtube/v3/docs/videos/insert). Would set title, description, tags, and schedule publish time. Requires OAuth 2.0 setup.

**Effort:** ~2–3 days

---

## Build Order (Recommended)

```
Week 1   →  Master Orchestrator  (connects what you already have)
Week 1   →  Length Adjuster      (small, needed for compliance)
Week 2–3 →  Music Generator      (biggest new feature)
Optional →  YouTube Auto-Upload
```

---

## Tech Stack

| Tool | Used for |
|------|---------|
| Python 3.10+ | All scripts |
| FFmpeg | Video cutting, final export |
| MoviePy | Audio mixing (Background_Audio) |
| OpenAI Whisper | Speech-to-text transcription |
| Pillow | Subtitle rendering frame-by-frame |

---

## Quick Setup (once Orchestrator exists)

```bash
# Clone this repo and all sub-tools
git clone https://github.com/Liq0et-ev/Content_Maker
git clone https://github.com/Liq0et-ev/One_Minute_Videos
git clone https://github.com/Liq0et-ev/Second_Try_For_YouTube_videos
git clone https://github.com/Liq0et-ev/Background_Audio

# Install dependencies
pip install moviepy openai-whisper pillow

# Run the pipeline
python Content_Maker/run.py --input ./raw --output ./final
```

---

*3 of 5 core pieces built · orchestrator + length adjuster + optional music gen remaining*
