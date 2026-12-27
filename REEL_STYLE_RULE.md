# REEL_STYLE_RULE.md

> **Status:** `STARTER_DEFAULT` — `style_reference/` is currently empty. Drop a sample `.mp4`, `.mov`, or `.webm` Reel into `style_reference/` and ask to re-analyze it to replace the `[PLACEHOLDER]` values below with measured metrics, or confirm you want to use these modern 9:16 defaults.

---

## Reference Metadata
- **Reference video:** `[PLACEHOLDER — e.g., style_reference/sample.mp4]`
- **Canvas:** `1080x1920` (9:16 vertical)
- **Frame rate:** `30 fps` (`[PLACEHOLDER — override with reference fps]`)
- **Target duration:** `30–45 seconds`

---

## 1. Script Structure
- **Hook timing:** First `2.0–3.0 seconds` (`5–10 words`) — open directly with a bold claim, pattern interrupt, or curiosity gap. No greeting or intro fluff.
- **Target WPM:** `155–175 WPM` (`[PLACEHOLDER — measured WPM from Whisper transcript]`)
- **Total word count:** `~80–125 words` for a `30–45s` Reel.
- **Body cadence:** Short, punchy sentences (`6–12 words` each), one idea per beat. Change visual state or angle every beat.
- **Loop / CTA style:** `[PLACEHOLDER — e.g., seamless loop back to hook phrase OR crisp 2–3s CTA: "Save this for later" / "Comment <KEYWORD>"]`
- **Default outline:**
  1. **Hook (`0–3s`):** Problem, contrarian take, or surprising stat.
  2. **Value / Beats (`3–35s`):** 3 tight points or step-by-step payoff.
  3. **Payoff + Loop/CTA (`35–42s`):** Memorable closing line that connects cleanly back to the hook.

---

## 2. Voiceover Profile (Edge TTS)
- **Executable:** `.\.venv\Scripts\edge-tts.exe`
- **Default voice:** `en-US-AndrewMultilingualNeural` (`[PLACEHOLDER — match reference gender/accent/energy]`)
  - Alternatives: `en-US-AriaNeural`, `en-US-BrianMultilingualNeural`, `en-IN-NeerjaExpressiveNeural`, `hi-IN-MadhurNeural`
- **Speaking rate:** `+8%` (`[PLACEHOLDER — tune to hit target WPM]`)
- **Pitch:** `+0Hz` (`[PLACEHOLDER — e.g., -2Hz for authoritative, +2Hz for energetic]`)
- **Tone:** Crisp, conversational, confident, minimal pauses between beats.

---

## 3. Captions (Word-Synced from `scripts/captions.json`)
- **Source timing:** Generated with `.\.venv\Scripts\whisper.exe "scripts/voiceover.mp3" --model base --word_timestamps True --output_format json --output_dir "scripts"`
- **Font family:** `Inter`, `Montserrat`, or `Plus Jakarta Sans` ExtraBold/Black (`[PLACEHOLDER — place custom fonts in assets/]`)
- **Font size:** `68–76 px` (`[PLACEHOLDER — match reference scale]`)
- **Text casing:** Sentence case or ALL CAPS (`[PLACEHOLDER — default: uppercase for 2–3 word punch captions, bold title case for longer lines]`)
- **Primary color:** `#FFFFFF` (white) with subtle dark drop shadow / `4px` `#000000` stroke for contrast over any background.
- **Active word highlight:** `#FFD43B` (warm yellow) or `#22D3EE` (cyan) (`[PLACEHOLDER — match reference accent hex]`) with subtle `scale(1.08)` pop.
- **Max words per screen:** `2–4 words` per chunk (break naturally on punctuation or pauses `> 0.25s`).
- **Placement (9:16 Safe Zones on `1080x1920`):**
  - **Top unsafe zone:** keep `0px–220px` clear (status bar / back / search UI).
  - **Bottom unsafe zone:** keep `1540px–1920px` (`~380px`) clear (caption, username, audio bar).
  - **Right-edge icon column:** keep right `~140px` clear in the lower half (`y > 1050px`).
  - **Default caption anchor:** Horizontally centered, vertical band `y = 1220px–1420px` (or dead-center `y = 880px–1040px` when no subject face is centered).

---

## 4. Visuals, Transitions & Animations (HyperFrames)
- **Color palette:** `[PLACEHOLDER — extracted from reference frames]`
  - Default background: `#0B0D12` (deep charcoal/ink)
  - Default surface/card: `#151924` with `1px solid rgba(255,255,255,0.10)`
  - Default primary text: `#F8FAFC`
  - Default accent: `#FFD43B` / `#38BDF8`
- **Cut frequency:** Every `2.0–3.5 seconds` (`[PLACEHOLDER — measured via FFmpeg scene detection]`).
- **Zoom / pan rhythm:** Gentle continuous scale (`1.0 → 1.06`) on B-roll or punch-in `1.0 → 1.12` on key emphasis beats.
- **Transitions:** Clean hard cuts on beat changes; occasional `6–8 frame` whip/zoom or soft crossfade on major topic shifts.
- **Kinetic text motion:** Crisp ease-out entrance (`opacity: 0 → 1`, `y: 18px → 0px`, `150–220ms`), slight spring pop on active spoken word.
- **B-roll vs motion graphics:**
  - When `raw_videos/` contains clips: fill `1080x1920` (`object-fit: cover`), subtle vignette/dark gradient behind captions for legibility.
  - When `raw_videos/` is empty: build dynamic editorial cards, visual diagrams, stat counters, and kinetic typography scenes synced to each Whisper beat.
- **HyperFrames timing rule:** Drive every animation deterministically off the paused HyperFrames timeline synced to `scripts/captions.json` timestamps (`data-duration` matches audio length + `0.2–0.5s` tail pad).

---

## 5. Audio Mix
- **Voiceover loudness target:** `-14 LUFS` (acceptable range `-14` to `-16 LUFS`), true peak `-1.0 dBTP`.
- **Background music (`assets/`):** Duck under speech to `-24 dB` to `-20 dB` relative to voiceover (roughly `0.08–0.14` gain depending on track loudness); fade in over `0.3s` and fade out over `1.0s`.
- **SFX (`assets/`):** Subtle whoosh/pop/riser at `-18 dB` to `-14 dB` on major scene transitions and hook reveal only — never compete with speech.
- **Silence / trim:** Keep leading silence `< 0.1s` so the hook hits immediately.

---

## 6. Export Settings
- **Output path:** `export/<slug>.mp4`
- **Format:** H.264 MP4 (`yuv420p`), `1080x1920`, `30 fps` (or reference fps), AAC stereo audio (`48 kHz`, `192 kbps`).
- **Workflow gate:** Always run `npx hyperframes preview` and wait for explicit approval before rendering to `export/`.
