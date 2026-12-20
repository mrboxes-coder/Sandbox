---
name: particle-presentation-deck
description: Build a cinematic presentation as a single offline HTML file: a WebGL particle engine that reshapes per slide, glass cue cards, concept art formed from particles, in-key sound, and a speaker view on a second screen.
---

# Particle presentation deck

Use this skill when someone wants a talk, keynote or pitch built as a cinematic, offline HTML presentation instead of PowerPoint or Keynote. The format was created by Mufizal (Virtuos KL) for "Beyond Entertainment" at SIGGRAPH Asia 2026.

## Before building

Ask for, or confirm:

- the script or outline, slide by slide;
- the run-of-show timings;
- any concept art (16:9 works best);
- the evidence and sources to show on cards.

Build in rounds. Get the engine and three slides working, show them, then do the rest.

## 1. Engine

- Raw WebGL point sprites, about 64,000 particles. No framework.
- Each slide names a **formation**: a function that fills position and colour arrays (`Float32Array`, N×3).
- The vertex shader blends from the previous formation to the next over about 3 seconds. Use an outward "burst" at mid-transition and a slow camera drift.
- Additive glow on a dark background. Allow an optional light "paper" mode for a few statement slides.
- **Make each formation mean something on its slide**, for example a mirror for "reflection" or a printer for "digital back into real". Reuse and recolour formations before inventing new ones.

## 2. Slides as data

Keep the slides in one array:

```js
{ f:'circuit', ch:'Chapter label', layout:'left',
  h:'Headline with <em>accent</em>',
  cards:[[title, cue, source, tag], ...],
  allCards:false, art:false, credit:'', optional:false }
```

- Layouts: `title`, `left`, `statement`, `question`, `three`, `caption`.
- Text flies in with CSS animations over the canvas.

## 3. Navigation

| Key | Action |
|---|---|
| → / Space / Enter / PageDown | next |
| ← / PageUp / Backspace | back |
| Home / End | first / last slide |
| F | fullscreen |
| B | black screen |
| H | hide text |
| M | mute |
| S | skip the optional slides |
| N | speaker view |

Clickers send PageDown and PageUp, so always map those keys.

## 4. Glass cue cards

- Each card is `[title, cue, source, tag]`. Write the cue as a short reminder of what the speaker says, taken from the script, so the cards double as cue cards.
- Style: frosted glass with `backdrop-filter: blur()`. One card appears per click, with a spotlight on the current card and the earlier ones dimmed.
- Going back from the next slide lands with all cards shown.
- **Trap:** `backdrop-filter` silently stops working if the element or any ancestor animates opacity or has a filter. Slide the card in with a transform only. Fade an inner element instead, and dim a card's children rather than the card itself.
- Evidence cards always carry a source line. Don't overclaim.

## 5. Concept art formed by particles

- A Python (Pillow) build step crops each image to 16:9 and embeds two versions:
  - a **320×180 RGB grid** that the particles sample to form the image, filling the brightest pixels first;
  - a **1920×1080 JPEG** drawn as a textured quad that fades in once the particles arrive.
- As the art fades in, fade the particles out. On the next click the art dissolves back into particles.
- Add a gradient scrim behind the text and a small credit line.

## 6. Sound

- Use the Web Audio API: an ambient pad with one chord per section, and a soft swell on transitions.
- The card "ping" climbs through the notes of the current chord, starting around MIDI 74, at least 3 semitones apart. It must never play a note outside the chord.
- Start audio on the first click, because browsers block autoplay.

## 7. Speaker view (N)

- `window.open('', 'speakerView')` creates a blank pop-up. The deck writes the pop-up's DOM directly, so no server is needed.
- Update the pop-up on every slide change and card step. Keys pressed in either window drive the deck.
- Show:
  - the slide number, section and planned time window;
  - an elapsed timer that turns amber, then red, past the section's end;
  - the clock;
  - the script for **this** slide;
  - a strip of cue cards with the current one lit, scrolling to the matching paragraph;
  - the next slide's title;
  - collapsible "they say → answer" challenges for **this slide only**.
- Keep the notes in `notes.js` (`SECTIONS`, `NOTES[i] = {say, chal:[ids]}`, `CHAL[id] = {q, a}`). Markup in `say`:
  - a blank line starts a new paragraph;
  - `[...]` is a stage direction;
  - a line starting with `→` is a press prompt;
  - `**bold**` and `*accent*`.

## 8. Build and check

- `build.py` inlines the font (woff2 as base64), the art, the covers and `notes.js` into one `index.html`. Keep the source in `src.html` with placeholders.
- After every change, run headless Chrome with Playwright, using `--use-angle=swiftshader --enable-unsafe-swiftshader`:
  - screenshot every slide;
  - click through the cards;
  - open the speaker view and walk all slides;
  - collect page errors.
- **Look at the screenshots before saying anything is done.**

## Delivery

- Give the user one HTML file in a versioned folder (`Presentation vN/`), plus the source kit (`src.html`, `notes.js`, `build.py`, `art/`, `fonts/`).
- Setup on the day:
  1. Set displays to Extend.
  2. Open the deck fullscreen (F) on the projector.
  3. Press N and move the speaker view to the laptop.
  4. Click the slides window so the clicker drives it.
