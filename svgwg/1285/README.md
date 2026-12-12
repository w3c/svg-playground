# svgwg#1285: which `<svg>` `width`/`height` values set a natural size

Issue: https://github.com/w3c/svgwg/issues/1285 (spec PR https://github.com/w3c/svgwg/pull/1286)
CSS WG resolution: https://github.com/w3c/csswg-drafts/issues/14117#issuecomment-6803379771
Spec: https://w3c.github.io/svgwg/svg2-draft/coords.html#SizingSVGInCSS
WPT: https://wpt.fyi/results/css/css-sizing/svg-intrinsic-size-012.html

On an outermost `<svg>`, the `width` and `height` attributes do two jobs. They become the CSS `width` and `height` (presentation attributes), and they give the element its natural size, the size CSS falls back to when it says `auto`. The CSS WG resolved on 2026-11-11: "width and height only affect natural size if they're literal number-tokens, or dimension-tokens for an absolute length unit". These pages mostly measure the second job: CSS `width` and `height` are forced to `auto`, so what is left is the natural size or the 300×150 default.

**Status.** CSS WG resolved; SVG spec text in PR #1286. Negative values, `-0`, comments and escapes are not settled by the resolution and are being raised again with the CSS WG.

## Pages

| page | what it asks |
|---|---|
| [probe-svg-natural-size-values.html](probe-svg-natural-size-values.html) | A: a new `<svg>` per value, with every value of WPT `svg-intrinsic-size-012.html`. B: one `<svg>` set to 100×100, then the value is removed, emptied or made invalid. Does it go back to 300×150? C: the same kind of values on the root of an SVG loaded by `<img>`, `naturalWidth`/`naturalHeight`. |
| [probe-svg-natural-size-comments-escapes.html](probe-svg-natural-size-comments-escapes.html) | Values that are a single number or dimension only after CSS tokenizing: `100/**/`, `/**/100`, `10\px`, `10\70 x`, and values a comment splits in two: `100/**/px`, `10/**/0`. Measured as natural size only, with the presentation attribute in play, and in `<img>`. |

Controls, values probe: `96` must differ from no attribute (96×96 vs 300×150), `96px` measured twice must not differ, and in `<img>` `96` must differ from no attribute. Comments probe: `100` must differ from `trash`, `100` twice must not differ.

Expected values are those of the resolution, read as in PR #1286 (parse a component value, then a number or an absolute-unit dimension, not negative). For comments and escapes that reading is the open question.

## Results

### probe-svg-natural-size-values.html

From the files in [results/](results/), 2026-12-12. All four runs passed the controls. "WebKit main" is MiniBrowser from a local build of WebKit main on 2026-12-12, no patch.

| | Chrome 161 | Firefox 164 | STP 257 | WebKit main |
|---|---|---|---|---|
| A total (122) | 122 | 103 | 52 | 74 |
| B total (9) | 9 | 8 | 1 | 1 |
| C total (9) | 9 | 6 | 6 | 6 |

Section A, by group of values. "ok" means the result the resolution asks for.

| values | Chrome 161 | Firefox 164 | STP 257 | WebKit main |
|---|---|---|---|---|
| numbers and absolute units: `96`, `2.54cm`, `101.6Q`, `+100`, `1e2`, `100pX` … (12) | ok | ok | ok | ok |
| zero: `0`, `-0`, `0px`, `-0px`, `0cm`, `-0cm` (6): 0×0 | ok | ok | ok | ok |
| negative: `-1`, `-1px`, `-1cm`, `-1%` (4): 300×150 | ok | ok | ok | ok |
| percentages (3) | ok | ok | ok | ok |
| font-relative: `1em`, `1rem`, `1ex`, `1ch`, `1lh`, `0em` … (14) | ok | **counted** (e.g. `1em` 13×13) | **counted** | **counted** |
| viewport: `1vw`, `1vh`, `1vmin`, `1vmax`, `0vw` (5) | ok | **counted** | **counted** | **counted** |
| newer viewport: `1svw`, `1dvh`, `1vi`, `1vb` … (8) | ok | ok (unit not parsed) | **counted** | **counted** |
| container: `1cqw` … `0cqh` (8) | ok | ok (unit not parsed) | **counted** | **counted** |
| math without units: `calc(1)`, `sin(0)`, `calc(pi)` … (7) | ok | ok | **0×0** | ok |
| math with lengths: `calc(1px)`, `hypot(1px)` … (4) | ok | ok | ok | ok |
| `attr()`, `var()`, `inherit()`, `sibling-index()` (6) | ok | ok | ok | ok |
| empty, whitespace, `-`, `trash`, `1--n` (5) | ok | ok | ok | ok |

Section B, starting from `width="100" height="100"`:

| change | Chrome 161 | Firefox 164 | STP 257 | WebKit main |
|---|---|---|---|---|
| remove both, `""`, `trash`, `50%`, `calc(50px)`, `-5` | 300×150 | 300×150 | **100×100** | **100×100** |
| remove `width` only | 300×100 | 300×100 | **100×100** | **100×100** |
| `1em` | 300×150 | **13×13** | **13×13** | **13×13** |
| control: `50` | 50×50 | 50×50 | 50×50 | 50×50 |

Section C, `naturalWidth`×`naturalHeight` of `<img>`:

| root `width`/`height` | Chrome 161 | Firefox 164 | STP 257 | WebKit main |
|---|---|---|---|---|
| none, `50%`, `calc(96px)`, `-96` | 300×150 | 300×150 | 300×150 | 300×150 |
| `96`, `2.54cm` | 96×96 | 96×96 | 96×96 | 96×96 |
| `1em` | 300×150 | **16×16** | **16×16** | **16×16** |
| `1vw` | 300×150 | **0×0** | **0×0** | **0×0** |
| `1ch` | 300×150 | **8×8** | **8×8** | **8×8** |

Chrome follows the resolution everywhere (it changed on 2026-11-27, https://chromium-review.googlesource.com/c/chromium/src/+/8853353). Firefox still counts the font-relative and classic viewport units, and does not parse the newer ones at all, which is why those rows pass there. WebKit counts every relative unit, and keeps the old size when the value stops giving one (section B). STP 257 also gave math functions without units a size of 0; WebKit main no longer does, since https://bugs.webkit.org/show_bug.cgi?id=332968. Each engine applies the same rule inline (A) and in `<img>` (C); `em` differs between the two only because the probe page uses a 13px font. All four agree on negative values (no natural size) and on `-0` (0).

### probe-svg-natural-size-comments-escapes.html

From the files in [results/](results/), 2026-12-12, same four browsers. All passed the controls. "Expected" is the PR #1286 reading: the value is read as CSS tokens, so comments are dropped and escapes decoded.

| `width`/`height` | expected | Chrome 161 | Firefox 164 | STP 257 | WebKit main |
|---|---|---|---|---|---|
| `100/**/`, `/**/100`, ` 100 /* x */ `, `100px/**/` | 100×100 | 100×100 | **300×150** | 100×100 | 100×100 |
| `10\px`, `10\70 x`, `10p\x` | 10×10 | 10×10 | **300×150** | 10×10 | 10×10 |
| `100/**/px`, `10/**/0` (a comment splits the value) | 300×150 | 300×150 | 300×150 | 300×150 | 300×150 |

Those rows are section A (natural size only); section C (`<img>`) gives the same in every browser. In section B, where the presentation attribute is also in play, all four browsers give 100×100 and 10×10 for these values. So Firefox reads the attribute as CSS for the presentation attribute, and with a stricter parser, without comments or escapes, for the natural size. Chrome and WebKit read it as CSS for both.
