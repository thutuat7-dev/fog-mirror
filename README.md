# fog

A foggy bathroom mirror in your browser. Breathe to mist the glass, pinch to draw with your fingertip, and swipe with a fist to wipe it clear.

**Live demo:** https://thutuat7-dev.github.io/fog-mirror/

Everything runs locally in your browser. No video, audio, or data ever leaves your machine.

## Quick Guide

### Hand & Breath Gestures
- **Breathe:** Blow gently toward your microphone to fog up the glass where your breath lands.
- **Draw (`👌` OK pinch):** Touch your thumb and index fingertip together while keeping your other three fingers up. Move your hand to write on the fog.
- **Lift pen (`✋` open hand):** Separate your thumb and index finger to stop drawing — a faint aim ring follows your hand so you can line up your next stroke.
- **Wipe (`✊` fist):** Close your hand into a fist to stop drawing immediately, then swipe across the mirror to wipe a wide area clear like using your sleeve.

### Controls
- **Hold `Space`** — Fog up silently (without breathing)
- **`C`** — Clear your drawing (reset fog)
- **`S` or shutter button (bottom-right)** — Save a clean PNG snapshot
- **`brush` slider (bottom-left)** — Adjust drawing brush size
- **`Esc`** — Return to the start screen

### Run Locally
Because `getUserMedia` requires `https` or `localhost`:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000/fog.html`.
