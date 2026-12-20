# How the "Beyond Entertainment" deck was built

*SIGGRAPH Asia 2026 Birds of a Feather · Mufizal*

A few of you asked how the slides were made. Short answer: there's no PowerPoint or Keynote. The whole deck is a **single offline HTML file** (about 5.7 MB) that runs a real-time particle engine in the browser. I directed the concept, story and art. Claude (Anthropic's AI) wrote the code with me over many iterations.

This file explains how it works and includes a guide you can give to Claude, or any capable coding assistant, to build your own.

---

## What you saw

- **64,000 particles** that reshape into a new formation on every slide: a galaxy, a city, a circuit board, a dome, a printer, a landscape with a monolith. They fly from one formation to the next while the camera drifts.
- **Concept art made of particles.** On the art slides, the particles first arrange themselves into the painting, brightest areas first. Then the full-resolution image fades in over them. When you click on, the image dissolves back into particles, which fly to the next slide.
- **Glass cue cards.** Key points appear one at a time as frosted-glass cards over the scene. They work as my cue cards, and the audience only sees the point I'm making.
- **Music in key.** A soft ambient pad changes chord with each section. The "ping" when a card appears is always a note from the current chord, so it never clashes.
- **A speaker view.** Press **N** and a second window opens on the laptop. It shows the script for the current slide, which cue card is up, the next slide, a timer against the planned run-of-show, and the likely challenges for that slide, each with a short answer.
- **Fully offline.** The fonts, art, sound and data are all inside the HTML file, so there's no internet or install dependency on the day. Double-click it in Chrome and present.

---

## How it works (for the technical folks)

**Rendering.** Raw WebGL, with no engine or framework. Each particle is a point sprite. Each slide names a *formation*: a function that writes 64,000 positions and colours into typed arrays. The GPU blends between the previous formation and the next in a vertex shader, with a "burst" curve so particles scatter outward before they settle.

**Slides are data.** The deck is one array of slide objects:

```js
{ f:'circuit',            // which particle formation to show
  ch:'The reflection',    // chapter label
  layout:'left',          // text layout: left, statement, question, three, title...
  h:'Already <em>beyond entertainment</em>',
  cards:[ ['Cars learn to drive in our worlds',   // card title
           'GTA V frames plus a third of real data beat a full real dataset...', // cue
           'Richter et al., ECCV 2016',             // source
           'Self-driving'] ] }                     // tag
```

Adding a slide means adding an object to this array. Most of the design work goes into the formation functions.

**Art slides.** A small build script (Python with Pillow) crops each artwork to 16:9 and stores two versions in the HTML: a 320×180 colour grid that the particles sample to form the image, and a 1920×1080 JPEG for the final fade-in.

**Glass cards.** These use CSS `backdrop-filter: blur()`. One gotcha: if any parent element has an opacity animation, the blur silently stops working. So the cards slide in with a transform, and only the card's inner layer fades.

**Harmonic pings.** Web Audio API. Each section has a chord defined as MIDI notes. A card's ping picks the next chord tone upward from MIDI note 74, leaving at least three semitones between pings, so a run of cards plays a rising arpeggio in the current key.

**Speaker view.** `window.open()` creates a blank pop-up that the deck writes into directly, so there's no server and no second file. Every slide or card change updates it. Key presses in either window drive the same deck, so a clicker works whichever window has focus.

**Testing.** Headless Chrome (Playwright, using the SwiftShader software renderer) opens every slide, clicks through the cards and saves screenshots, so nothing breaks unnoticed.

---

## Build your own: a guide for your AI assistant

Paste the section below into Claude (or another coding assistant), along with your script or outline. Do it in rounds: get the engine and three slides working, then add the rest.

> **Brief: a particle-engine presentation deck**
>
> Build a presentation as a single self-contained HTML file that works offline in Chrome.
>
> 1. **Engine.** Raw WebGL point sprites, about 64k particles. Each slide names a formation function that fills position and colour arrays. Blend formations in the vertex shader over about 3 seconds, with an outward burst at mid-transition and a slow camera drift. Use additive glow on a dark background, with an optional light "paper" mode for a few slides.
> 2. **Slides as data.** An array of objects: formation, chapter label, layout (`title`, `left`, `statement`, `question`, `three`), HTML headline, optional `cards`. Text flies in with CSS animations over the WebGL canvas.
> 3. **Navigation.** → / Space / Enter / PageDown = next; ← / PageUp = back; Home / End; F = fullscreen; B = black screen; H = hide text; M = mute; N = speaker view. Clickers send PageDown and PageUp, so map those keys.
> 4. **Cue cards.** `cards: [[title, cue, source, tag], ...]`. Frosted glass (`backdrop-filter`), shown one per click with a spotlight on the current card. Going back from the next slide arrives with all cards shown. Put the fade on an inner element, never on the element that has the backdrop filter or its parents.
> 5. **Art slides.** A Python build step crops each image to 16:9 and embeds a 320×180 RGB grid (particles take colours from it, brightest pixels filled first) plus a 1920×1080 JPEG that fades in once the particles arrive. Add a gradient scrim behind the text and a small credit line.
> 6. **Sound.** Web Audio pad with one chord per section. Card "pings" choose notes from the current chord only. Audio starts on the first click, because browsers block autoplay.
> 7. **Speaker view (N).** Open a pop-up with `window.open('', name)` and write its DOM from the deck. Show: slide number and section, elapsed timer coloured against a run-of-show table, the script for this slide (stage directions styled differently), which card is up, the next slide's title, and collapsible "likely challenge → answer" notes for **this slide only**. Keep notes in a separate `notes.js` that the build step inlines.
> 8. **Build and check.** One `build.py` inlines the font, images and notes into `index.html`. After each change, screenshot every slide in headless Chrome, click through the cards, and fix anything that doesn't match what you meant before reporting it done.
>
> Keep it simple: reuse formations that already work rather than inventing new systems, and make the cards follow the latest script exactly.

---

## What I learned making it

- **Story first, effects second.** The particles only work because every formation means something on that slide: a mirror on "the mirror reflects back", a 3D printer on "digital back into real".
- **Cue cards help the audience too.** They always know which point you are on.
- **Revealing points one at a time keeps the room on you.** The speaker view is what makes that safe: your full script is always on the laptop.
- **Check every slide yourself.** The AI was fast, but the deck only got good when each change was checked against a screenshot.
- **The how is easy now. The what is the job.** That was the talk's point, and making the deck proved it.

Questions, or want to compare notes on your own build? Find me on LinkedIn.
