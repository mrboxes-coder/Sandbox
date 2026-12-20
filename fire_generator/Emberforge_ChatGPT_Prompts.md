# Emberforge Fire Generator: prompts for ChatGPT

Prepared by **Hong Brian Jaehyung** · November 2026

Two prompts. Use **Prompt A** to have ChatGPT explain the project to someone. Use **Prompt B** to have ChatGPT rebuild the generator from scratch. Both work best when you also attach the PDF breakdown and the app file `Emberforge_Fire_Generator.html`.

---

## Prompt A: explain how the graphics are made

```text
You are a patient technical tutor who understands both hand-drawn effects
animation and front-end graphics programming.

I am attaching two files:
1. "Emberforge Fire Generator: How the Graphics Are Made" (PDF) by
   Hong Brian Jaehyung. It is the full breakdown of the project.
2. Emberforge_Fire_Generator.html, the finished app (one HTML file, no
   libraries, works offline).

Explain to [AUDIENCE: e.g. an animator who does not code / a programmer who
does not animate / my supervisor] how the fire graphics in this app are
created. Use the PDF as your source of truth and do not invent features.

Cover these points, in this order, with one short section each:
1. The core idea in one sentence: the fire is a solid body that snakes
   upward, invisible circles of rising air carve holes, bites and
   broken-off pieces out of it, and three colour lanes sit inside a dark
   rim that always wraps the edge.
2. The animation principles it follows (updraft, S-to-C curves, break-off
   and shrink, squash and stretch of the base, darkest colour on the edge)
   and which part of the engine produces each one.
3. The body: a round bulb plus a long column whose bends travel upward at
   a steady speed.
4. The air: edge circles and deep circles, how they are born, grow, rise,
   break through, and cut pieces off near the top. Also the inner-only
   "heat" circles.
5. The colour lanes: why the rim is guaranteed, how the insets work, and
   what the three lane-thickness sliders change.
6. Time and looping: ticks, the exposure sheet (on ones / on twos / varied
   holds) and why every loop is seamless.
7. Rendering: the smooth (vector, anti-aliased) renderer and the pixel
   renderer, step by step.
8. Export: PNG, animated PNG, and sprite sheets in TVPaint's five shapes.
9. How it was made: the feedback rounds, the reference-video study, and
   the tools that were used (see the "Tools used" section).
10. How it was verified (seamless loop test, outline test, placement test).

Rules:
- Plain language first, then the technical term in brackets.
- Point to the matching figure or table in the PDF when it helps
  ("see the layer build-up figure").
- No AI image generation was used; every frame is computed by code. Say so.
- Finish with a 5-question quiz with answers, so I can check that the
  explanation landed.
```

---

## Prompt B: rebuild the generator from scratch

```text
You are a senior graphics programmer and effects animator. Build a
procedural, hand-drawn-style FIRE ANIMATION GENERATOR as ONE self-contained
HTML file (HTML + CSS + vanilla JavaScript; no libraries, no network calls,
works offline). It must loop seamlessly and export game-ready sprites.

== 1. VISUAL MODEL (the most important part) ==
The fire is a SOLID BODY carved by INVISIBLE RISING AIR.
- Body = 1 to 3 "columns". Each column is a ribbon around a centre line
  (the spine). Its half-width along its height u (0 = underside, 1 = top):
    if u < 0.14: round bulb, w = sqrt(b*(2-b)) with b = u/0.14
    else: blend from the bulb into a column 0.66 -> 0.34 of the bulb width
          (smoothstep from u = 0.14 to 0.36), with a short point over the
          last 10%: multiply by min(1,(1-u)/0.1)^0.7
- Spine x(y,t) = travelling S-wave whose amplitude grows with height:
    a(y) = A * (y/H)^0.9, A = H*(0.10 + 0.10*turbulence)
    x = a(y)*( sin(2pi(y/L1 - n1*t/loop) + p1)
             + 0.38*sin(2pi(y/L2 - n2*t/loop) + p2) ) + lean + wind shear
  Features travel up at speed v = H*(0.034 + 0.026*turbulence) per tick.
  Choose integer cycles n = max(1, round(loop*v/targetWavelength)) and set
  L = v*loop/n, so every wave repeats exactly once per loop. Use target
  wavelengths ~0.62H for the main wave and ~0.38H for the second wave,
  which travels at 0.75v.
- Add travelling width bulges (+/-10-22%), slightly different left/right
  edge wobble, a top that flickers +/-7%, and a base blob that breathes in
  step with the main wave (squash = shorter and wider, then stretch).
- AIR CIRCLES carve the body (subtract them):
  * ~0.9-1.9 circles born per tick, stratified in time with jitter.
  * ~60% EDGE circles: born at 0.85-1.15 of the local half-width from the
    spine, so they scallop the edge. ~40% DEEP circles: born at 0.1-0.65
    of the half-width (more deep ones high up, so the top breaks apart).
  * Each rises with the flame: y = y0 + rise*a*(1 + 0.015a), rise =
    v*(0.85-1.2); drifts outward to 0.95-1.25 of the half-width until it
    breaks through; radius grows over 4-9 ticks from slightly BELOW zero
    (so the inner colours show a spot, then a ring, before the hole opens)
    to 0.2-0.6 of the local width, and grows by up to 1.5x with height.
  * Holes stretch upward up to 1.35x and have a gentle wobble (two small
    sine harmonics on the radius), so they never look cookie-cut.
  * High up, where the column is thin, circles cut it: the pieces above
    become crescents and hooks and are eaten away within 2-4 drawings.
    These pieces come from the subtraction itself, not from drawing them.
- HEAT CIRCLES: a second, smaller set that only carves the inner colours,
  so the hot core shows orange spots, streaks and scalloped edges.

== 2. COLOUR LANES AND THE DARK RIM ==
Three inks: outer edge (darkest), middle flame, hot core.
- The darkest colour must ALWAYS be on the edge, including inside bites,
  around holes and under the bulb. Never let inner colours be trimmed by
  the silhouette.
- Build two INSETS of the final outer shape: middle inset = outer moved
  inward by the rim; core inset = rim + middle band. Offset each side
  horizontally by rim * sqrt(1 + slope^2), capped at 4x, keeping each
  point at its own height (this cannot fold over); where the sides cross,
  collapse them to their midpoint.
- Rim thickness varies: thicker low on the bulb and on the outside of
  bends (use the spine's second difference), thinner up high, +/-25%
  travelling variation, never thinner than ~1 px at the sprite's size.
- Around every hole: middle hole radius >= r + rim, core hole radius >=
  r + rim + ring.
- Inner colour shapes meander (wander) and swell into travelling blobs
  (bead), and lag the outer body by 1-2 ticks, but are clipped to their
  inset.
- Lane sliders (0-100, default 50): edge and middle thickness =
  2^((v-50)/30) x default; core size = 0.5 + v/100 x default.

== 3. TIME AND LOOPING ==
- A drawing (cel) is held for an integer number of ticks. Modes: on ones,
  on twos, or on twos with varied holds (in each 12-drawing phrase, drawings
  3 and 8 last 1 tick and drawings 5 and 10 last 3 ticks).
- Sample each drawing at its own start tick, so holds never make the
  speed jerk.
- Everything periodic: waves use whole cycles per loop; every circle is
  re-born once per loop. To draw time t, loop over its ages
  a = wrap(t - birth, loop) + k*loop while a < life.
- Use a seeded PRNG with a FIXED draw order, so moving a slider reshapes
  the same flame instead of re-rolling it.

== 4. RENDERING ==
Smooth (default, anti-aliased, high resolution):
  Canvas 2D + Path2D; draw curves as quadratic segments through midpoints;
  tips are sharp corners where the left and right runs meet.
  1 back of torch mount  2 smoke  3 sheet A: fill outer body, then cut the
  outer holes (destination-out)  4 for middle, then core: on sheet B fill
  the colour, keep it only inside its inset (destination-in with an inset
  mask on sheet C), cut its holes, then paint onto A (source-atop)
  5 optional glow (shadowBlur in the outer colour)  6 embers  7 front of
  torch mount.
Pixel (hard edges):
  Palette-index buffer; even-odd scanline fill at pixel centres; inner
  inks only where an inset "gate" buffer allows; cut holes in the order
  core -> middle -> outer.
Fit: compute all drawings first, then shrink uniformly about the root
only if something would leave the canvas.

== 5. EXPORT ==
Write the PNG encoder yourself: 8-bit RGBA, filter "Up" per tile band,
deflate with CompressionStream streamed band by band. Animated PNG (APNG):
frame delay = hold ticks / fps, every frame replaces the last.
Sprite sheets in TVPaint's Sprite Generator shapes: Rectangle (rows, first
image top-left, user-chosen columns), Horizontal (1 line), Vertical
(1 column), Diagonal (top-left down to bottom-right), Anti-Diagonal
(top-right down to bottom-left). Option: repeat held cels for fixed-FPS
engines. Limits: frame <= 4096 px per side, sheet <= 16384 px per side
and <= 64 megapixels.

== 6. UI ==
Live preview with play/pause, scrubber and step buttons, exposure strip
with thumbnails, presets (Wall torch with a cup and bracket, Campfire,
Frostfire, Arcane, Venom), three colour swatches, lane thickness
sliders, resolution 16-2048 px plus custom sizes, edge style
(Smooth / Pixel), drawings (8-64), FPS, cel timing, wind (left / none /
right), intensity, turbulence, seed with a randomize button, layers
(torch mount, smoke, embers, glow). Save settings in localStorage.

== 7. ACCEPTANCE TESTS (do these before calling it done) ==
- Seamless loop: the scene just before the loop end equals the scene just
  after the start (max difference ~0.001 units).
- Outline: render with pure red / green / blue inks and check that 0% of
  outline pixels are green or blue (except where a campfire meets the
  ground).
- Sprite sheet: export numbered solid-colour test frames in all five
  shapes and decode them; every frame must be in the right cell.
- Exports decode as RGBA PNG/APNG; no console errors; drawing a 1024 px
  frame takes well under 16 ms.
Work in small steps. After each step, render a contact sheet of the loop
and compare it with the visual model above before moving on.
```

---

## Useful follow-up prompts

- "Draw the pipeline as a diagram: settings → scene builder → renderer → export."
- "Show the formula for the column profile and plot it."
- "Walk me through one air circle's life, drawing by drawing."
- "What would I change to make the fire branch out more at the sides?"
- "Explain the difference between the smooth and pixel renderers to a pixel artist."
