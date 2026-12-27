# Reel Creator — Project Conventions

## Python Environment (`.venv`)
Always reuse the local virtual environment instead of installing into system Python:

- **Activate (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
- **Direct executables (no activation needed):**
  - Python: `.\.venv\Scripts\python.exe`
  - Whisper (`openai-whisper`, CPU PyTorch): `.\.venv\Scripts\whisper.exe`
  - Edge TTS (`edge-tts`): `.\.venv\Scripts\edge-tts.exe`

Example commands:
```powershell
.\.venv\Scripts\edge-tts.exe --voice "en-US-AndrewMultilingualNeural" --rate "+5%" --file "scripts/latest_script.txt" --write-media "scripts/voiceover.mp3"
.\.venv\Scripts\whisper.exe "scripts/voiceover.mp3" --model base --word_timestamps True --output_format json --output_dir "scripts"
```

## External Tools
- **FFmpeg / FFprobe:** `C:\Users\ishan\AppData\Local\Programs\ffmpeg\bin\` (added to User `PATH`; restart terminal/IDE if not yet inherited).
- **HyperFrames CLI:** Run via `npx hyperframes <command>` (uses Chrome at `C:\Program Files\Google\Chrome\Application\chrome.exe`).
- **HyperFrames Core Skills:** Installed locally in `.agents/skills/` (`hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling`).

## Folder Structure
- `raw_videos/` — Source clips and B-roll
- `assets/` — Background music, SFX, overlays, and custom fonts
- `style_reference/` — Sample 9:16 Reels (`.mp4`, `.mov`, `.webm`) to analyze and clone into `REEL_STYLE_RULE.md`
- `scripts/` — Generated scripts (`latest_script.txt`), voiceover audio (`voiceover.mp3`), and Whisper timestamp JSON (`captions.json`)
- `export/` — Final rendered `1080x1920` H.264 MP4 reels (`yuv420p`, AAC audio)

## Style Rule & Safe Zones
- Always read and follow `REEL_STYLE_RULE.md` before writing scripts, generating voiceovers, or composing Reels.
- Default 9:16 Reels UI safe zones (`1080x1920`): keep top `~220px` and bottom `~380px` clear of critical text/captions.
- Preview with `npx hyperframes preview` and wait for approval before final rendering to `export/`.
