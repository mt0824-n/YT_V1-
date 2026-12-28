# YT_V1- — `@peak land` Zero-Budget Video Factory

Reusable, **$0-budget, CPU-only** production pipeline for creating:
- **Long-form YouTube videos** (`1920×1080`, 16:9, 30 fps, ~8–11 min with fast 14–18s cold open)
- **Teaser Reels / YouTube Shorts / TikToks** (`1080×1920`, 9:16, 30 fps, `<58s`, safe-zone locked)
- **Showcases & previews** (45s multi-scene visual QA cuts)

Powered by **Remotion 4**, **FFmpeg**, **Kokoro-82M INT8 ONNX** (Apache-2.0 offline multi-voice TTS), **edge-tts**, **faster-whisper**, **rembg `u2netp`** (MIT), **Depth-Anything-V2-Small INT8 ONNX** (Apache-2.0), and **22 Mixkit Free License SFX**.

> **For AI agents:** Read [`AGENTS.md`](./AGENTS.md) and [`.agents/skills/yt-video-factory/SKILL.md`](./.agents/skills/yt-video-factory/SKILL.md) before modifying scenes or rendering a new episode.

---

## Quickstart (Fresh Cloud VM)

Clone this repo and run the idempotent bootstrap script once:

```bash
git clone https://github.com/mt0824-n/YT_V1-.git
cd YT_V1-
bash setup/env-setup.sh
```

`setup/env-setup.sh` sets up:
1. Shell `PATH` pointing at `$HOME/.venv/bin`
2. System packages: `ffmpeg`, `espeak-ng`, `fonts-montserrat`, `fonts-bebas-neue`, `curl`, `jq`
3. Python 3 virtual environment (`$HOME/.venv`) with audio, vision, whisper, and Google API packages
4. Commercial-safe CPU models: `u2netp`, `Depth-Anything-V2-Small` INT8 ONNX, `Kokoro-82M` INT8 ONNX
5. OFL fonts copied into `remotion_template/public/fonts/`
6. `npm ci` inside `remotion_template/`
7. All 22 Mixkit Free License SFX downloaded and normalized to `48 kHz` stereo WAV in `assets/sfx_real/`

Verify the Remotion template compiles cleanly:

```bash
cd remotion_template && npm run lint
```

---

## Repository Structure

```text
YT_V1-/
├── AGENTS.md                        # Complete operating instructions & bug guardrails for AI agents
├── README.md                        # Quickstart & usage guide
├── .agents/skills/yt-video-factory/ # Reusable Antigravity skill (auto-linked by env-setup.sh)
├── setup/
│   ├── env-setup.sh                 # 7-step idempotent VM bootstrap
│   └── fetch_sfx.py                 # Downloads & inspects 22 Mixkit SFX -> 48 kHz stereo WAV
├── pipeline/
│   ├── audio_v4.py                  # Multi-voice TTS + 5-emotion prosody + 4-layer Mixkit foley mixer
│   ├── depth_parallax.py            # CPU 2.5D parallax generator (Depth-Anything-V2-Small INT8)
│   ├── build_captions.py            # Word-highlighted .ass & uploadable .srt caption generator
│   ├── make_watermark.py            # 2x-supersampled dual-corner @peak land watermark PNG CLI
│   └── concat_and_qa.py             # Lossless chunk concat + watermark overlay + QA scanner
├── remotion_template/               # Remotion 4 + React 19 + TypeScript template
│   ├── src/full/                    # 16:9 long-form composition (FullTop10V4)
│   ├── src/reel/                    # 9:16 45s spoiler-free teaser composition (TeaserReel45)
│   ├── src/scenes/                  # Reusable motion-graphics scenes (V4Showcase)
│   └── public/*_manifest.json       # Example word-synced timing manifests (lightweight JSON only)
├── configs/
│   ├── episode_template.json        # Starter blueprint for a new episode
│   ├── sfx_manifest.json            # Mixkit SFX metadata & URLs (no audio binaries committed)
│   └── watermark_config.example.json
├── examples/top10_memes_2026/       # Reference scripts & CC attribution JSON from episode #1
└── docs/
    ├── PRODUCTION_PLAYBOOK.md       # Retention, voice casting, SFX cake, & parallax recipes
    └── PREFLIGHT_CHECKLIST.md       # Pre-render, post-render QA, & upload safety checks
```

> Heavy media (`*.mp4`, `*.wav`, `*.m4a`, `*.mp3`, `*.png`, `*.jpg`), `.venv`, `node_modules`, `bundle*`, ONNX model weights, user clips, and credentials are intentionally excluded by `.gitignore`.

---

## Common Commands

### 1. Generate Channel Watermarks (`@peak land`)
```bash
# Landscape 16:9 (top-right pill + subtle bottom-right stamp)
python pipeline/make_watermark.py --handle "@peak land" --mode landscape --out assets/watermark_16x9.png

# Vertical 9:16 (safe-zone anchors clear of Shorts/Reels/TikTok UI)
python pipeline/make_watermark.py --handle "@peak land" --mode vertical --out assets/watermark_9x16.png
```

### 2. Re-fetch SFX Manually (Optional)
```bash
python setup/fetch_sfx.py --manifest configs/sfx_manifest.json --out-dir assets/sfx_real
```

### 3. Preview / Bundle / Render Remotion Compositions
Inside `remotion_template/` (after staging local episode media into `public/media/` and regenerating `public/*_manifest.json`):
```bash
npm run dev    # Remotion Studio
npm run lint   # eslint src && tsc
npm run build  # Pre-builds bundle (use for chunked CPU renders)

# Example chunked render (2,200–3,100 frames per chunk stays under 10-min timeouts)
npx remotion render build FullTop10V4 ../output/part_00.mp4 --frames=0-2201 --muted --crf=19 --concurrency=4
npx remotion render build TeaserReel45 ../output/reel_raw.mp4 --muted --crf=19 --concurrency=4
```

### 4. Concatenate Chunks, Overlay Watermark & Run Automated QA
```bash
python pipeline/concat_and_qa.py \
  --chunks output/part_00.mp4 output/part_01.mp4 \
  --audio output/master_48k.m4a \
  --watermark assets/watermark_16x9.png \
  --fade-out-s 1.0 \
  --out output/final_16x9.mp4

# QA only on an existing MP4 (ffprobe + ebur128 + 2 fps blank-frame scan)
python pipeline/concat_and_qa.py --qa-only --out output/final_16x9.mp4
```

---

## Starting a New Episode on a Fresh VM

1. Run `bash setup/env-setup.sh`.
2. Copy `configs/episode_template.json` to `episodes/<slug>/episode.json` and fill in your topic, segments, and ranked list.
3. Point `YT_PROJECT_DIR` to your episode working directory (defaults to the repo root).
4. Place raw source clips in `assets/inbox/` (or pull from Google Drive when connected), crop black bars with `cropdetect`, and mute Fair Use reference audio under narration.
5. Generate TTS + SFX mix (`pipeline/audio_v4.py`), align word timestamps with `faster-whisper` (via numpy array — see [`AGENTS.md`](./AGENTS.md)), render chunks via Remotion, apply `concat_and_qa.py`, and run [`docs/PREFLIGHT_CHECKLIST.md`](./docs/PREFLIGHT_CHECKLIST.md).
6. For reference, [`examples/top10_memes_2026/`](./examples/top10_memes_2026/) holds the full scripts and CC credit records from the first `@peak land` release.
