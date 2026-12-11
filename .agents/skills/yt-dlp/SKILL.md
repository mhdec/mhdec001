---
name: yt-dlp
description: >-
  Download videos, extract audio, fetch metadata/subtitles, or integrate media
  extraction using yt-dlp (CLI or Python API). Use this skill whenever the user
  asks to download or inspect online media, YouTube videos, playlists, or
  streams.
---

# yt-dlp Skill

Use `yt-dlp` via CLI or its Python module (`yt_dlp`) to inspect, extract metadata/subtitles, or download video and audio streams.

## 1. Pre-flight Check

Before running downloads or merging streams, verify tool availability:
```bash
yt-dlp --version
which ffmpeg || echo "ffmpeg not installed (needed for merging separate video+audio streams or audio conversion)"
```

## 2. Common CLI Workflows

### Inspect Formats & Metadata (No Download)
- **List available formats**:
  ```bash
  yt-dlp -F "<URL>"
  ```
- **Dump metadata as JSON**:
  ```bash
  yt-dlp --dump-json --no-download "<URL>"
  ```
- **Flat playlist inspection (fast)**:
  ```bash
  yt-dlp --flat-playlist --dump-json "<PLAYLIST_URL>"
  ```

### Download Video
- **Best MP4 (compatible video + m4a audio)**:
  ```bash
  yt-dlp -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4] / bv*+ba/b" -o "%(title)s [%(id)s].%(ext)s" "<URL>"
  ```
- **Limit resolution (e.g., max 1080p)**:
  ```bash
  yt-dlp -S "res:1080,ext:mp4:m4a" "<URL>"
  ```

### Extract Audio Only
- **Convert to MP3 / M4A (requires `ffmpeg`)**:
  ```bash
  yt-dlp -x --audio-format mp3 --audio-quality 0 "<URL>"
  ```

### Subtitles & Transcripts
- **List available subtitles**:
  ```bash
  yt-dlp --list-subs "<URL>"
  ```
- **Download subtitles (including auto-generated) without video**:
  ```bash
  yt-dlp --write-subs --write-auto-subs --sub-langs "ko,en" --skip-download "<URL>"
  ```

## 3. Python API Usage (`yt_dlp.YoutubeDL`)

When embedding `yt-dlp` in Python scripts rather than shelling out:

```python
import yt_dlp

ydl_opts = {
    "format": "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best",
    "outtmpl": "%(title)s [%(id)s].%(ext)s",
    "quiet": True,
    "no_warnings": True,
}

# Extract metadata only (download=False)
with yt_dlp.YoutubeDL(ydl_opts) as ydl:
    info = ydl.extract_info(url, download=False)
    print(info.get("title"), info.get("duration"))
```

## 4. Verification

After running a download or extraction:
1. Check the exit code (`0` = success).
2. Verify the output file exists and is non-empty (`ls -lh`).
3. If stream merging or audio extraction failed due to missing `ffmpeg`, either install `ffmpeg` or select a pre-merged format (`-f "b[ext=mp4]"`).
