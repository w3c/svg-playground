# csswg#15052: feTurbulence, gradient vectors longer than 1 and the zero vector

Issue: https://github.com/w3c/csswg-drafts/issues/15052
Spec: https://drafts.csswg.org/filter-effects-1/#feTurbulenceElement

Filter Effects 1 gives C code as "the exact algorithm used for this filter effect". Its `init()` has two rules for the random gradient vectors that SVG 1.1 did not have:

- `do { ... } while (both components are 0)`: a (0, 0) vector is drawn again. Agreed by the SVG WG on 2015-01-15 (https://www.w3.org/2015/01/15-svg-minutes.html), after a report that some seeds (514 among them) left voids in the noise (https://lists.w3.org/Archives/Public/www-svg/2015Jan/0005.html). In the SVG 1.1 code, a (0, 0) vector is divided by its length, 0. The result of 0 / 0 is not a number, so the noise value is not a number in every lattice cell that has this vector at one of its corners, and these cells are drawn without noise.
- `if (s > 1) { i--; continue; }`: a vector longer than 1 is drawn again, so that all directions are equally likely. Added in 2018 for https://github.com/w3c/fxtf-drafts/issues/115.

Each redrawn vector consumes two random numbers, so every later gradient and the lattice shuffle change: the whole image differs, not one spot.

**Status.** Not resolved. The proposal in the issue: remove the `if (s > 1)` rule, so the spec matches all implementations and existing content.

## Pages

| page | what it asks |
|---|---|
| [probe-feturbulence-zero-vector.html](probe-feturbulence-zero-vector.html) | Draws `feTurbulence` for several seeds, reads the pixels through a canvas, and compares them with three images computed in the page by a JavaScript copy of the spec C code: **redraw** (zero vector drawn again, no length rule), **keep** (zero vector kept as (0, 0)), **spec** (current spec text, both rules). The closest image names what the browser computes. |

The page shows the JavaScript copy of the spec code it uses. Its controls: the spec's own test of the random number generator (the 10000th number from seed 1 is 1043618065); seed 1 must be close to the computed image (must not change); seed 1 must be far from the seed 2 image (must change); no drawing may be blank.

Version 2 of the page adds pair rows. Each vector takes two numbers from the random sequence. With seed 1657836, the sequence starts 2093445888, 172967168, and both numbers give a component of 0, so the first vector is (0, 0) and is drawn again from the next numbers. Those are exactly the sequence of seed 172967168 from its start, so the two seeds must draw the same noise. The 2018 rule is applied to the same numbers in both, so this holds with or without it. The same goes for 4526555 (sequence 915882240, 70025984, ...) and 70025984. This is the planned WPT reftest. Runs of version 2 are named `-v2`.

## Results

From the files in [results/](results/), version 1, 2026-12-17. All runs passed their controls, and the check by eye agreed with the canvas read on every row.

Mean difference to each computed image (premultiplied RGBA, 0 to 255). The closest one is in bold.

| seed | Safari Technology Preview 258 | Firefox 164 | Chrome 162 |
|---|---|---|---|
| 1 (no zero vector) | **redraw = keep 0.38**, spec 19.32 | **redraw = keep 0.25**, spec 19.39 | **redraw = keep 0.25**, spec 19.36 |
| 346 | **redraw 0.38**, keep 20.01, spec 21.48 | **redraw 0.25**, keep 19.98, spec 21.61 | redraw 20.07, **keep 0.26**, spec 21.00 |
| 514 | **redraw 0.39**, keep 21.21, spec 20.95 | **redraw 0.25**, keep 21.21, spec 20.93 | redraw 21.26, **keep 0.25**, spec 20.61 |
| 1155 | **redraw 0.38**, keep 19.58, spec 18.67 | **redraw 0.26**, keep 19.63, spec 18.64 | redraw 19.60, **keep 0.26**, spec 19.02 |
| 1519 | **redraw 0.38**, keep 18.98, spec 19.15 | **redraw 0.26**, keep 19.02, spec 19.22 | redraw 19.02, **keep 0.25**, spec 21.45 |

So none of the three matches the current spec text, for any seed. In Safari and Firefox the zero vector is drawn again, as agreed in 2015. In Chrome it is kept as (0, 0), so on these seeds the whole image differs from Safari and Firefox.

Version 2, 2026-12-17, the pair rows. All runs passed their controls (the same markup twice is identical; seeds 1, 2 against 3, 4 differ), and the check by eye agreed with the canvas read.

| pair | Safari Technology Preview 258 | Firefox 164 | Chrome 162 |
|---|---|---|---|
| 1657836 = 172967168, 4526555 = 70025984 | identical | identical | differs (19948 of 21000 pixels) |
