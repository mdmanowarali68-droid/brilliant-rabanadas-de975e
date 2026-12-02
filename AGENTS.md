# AGENTS.md

## What this is
A single-page romantic birthday surprise for "Shivu". The user explicitly asked for **all code in one `index.html`** using plain HTML/CSS/vanilla JS. Do not add a framework, bundler or build step, and do not split the file into modules.

## Layout
- `index.html` contains all markup, CSS (in `<style>`) and JS (in one `<script>` IIFE).
- `photos/` holds the owner's photos (`photo1.jpg` to `photo5.jpg`). The owner adds these, and placeholders render when they're missing.
- `music/` holds the optional `romantic.mp3`. When it's missing, a Web Audio fallback plays instead.
- `netlify.toml` sets `publish = "."` with no build command.

## Script architecture (inside the IIFE)
- `CONFIG` (top of the script) is the only block the owner is expected to edit: photo paths and captions, music path and volume, and the letter text.
- `SPRITES` holds pre-rendered offscreen canvases (glowing hearts, flowers, sparkle) so the per-frame draws avoid `shadowBlur`.
- `Ambient` runs the `#bg` canvas behind the content: twinkling stars and floating hearts, flowers and sparkles. It runs continuously, and particle counts scale with screen size.
- `FX` runs the `#fx` canvas above the content: fireworks (heart, ring and peony shapes), confetti and heart bursts. Its rAF loop runs only while particles exist and is capped for mobile. `FX.show(ms, every)` returns a stop function.
- `Music` creates the AudioContext synchronously inside the "Open" click so browser autoplay rules are satisfied. It tries the mp3 first and falls back to a scheduled music-box synth (I–V–vi–IV with an original melody). Pause and play use `audio.pause()` or `ctx.suspend()/resume()`.
- `splitLetters()` wraps heading characters in `.ch` spans with staggered `animation-delay` values. Emoji are kept as separate elements so gradient text clipping doesn't hide them.
- IntersectionObservers handle `.reveal` scroll-ins, start the letter typing once, and run the final-section fireworks only while that section is visible.

## Conventions and gotchas
- Before opening, `body.locked` hides `main` and stops scrolling. `body.opened` triggers the celebration CSS animations.
- Don't put `.reveal` on an element that already uses `transform` for something else (it overrides it). Wrap it instead, as done for the gift stage and the gallery frames.
- Images go through `/.netlify/images` only on non-localhost http(s). If that fails they fall back to the raw path, and then to the placeholder.
- `prefers-reduced-motion` is respected in both CSS and JS (fewer particles, instant typing).
