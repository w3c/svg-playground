# svgwg#1054: radialGradient, where is the focal point when fx or fy is missing or invalid?

Issue: https://github.com/w3c/svgwg/issues/1054
Spec: https://w3c.github.io/svgwg/svg2-draft/pservers.html#RadialGradientElementFXAttribute and https://w3c.github.io/svgwg/svg2-draft/pservers.html#PaintServerTemplates

SVG 1.1 said: "If attribute 'fx' is not specified, 'fx' will coincide with the presentational value of 'cx' for the element whether the value for 'cx' was inherited or not." On 2026-01-29 the WG resolved, for the DOM initial value: "fx/fy will have default values of 50% if not specified independent of the specified value of cx/cy" (https://www.w3.org/2026/01/29-svg-minutes.html). The spec edit for it (https://github.com/w3c/svgwg/commit/aaeec45a) set the initial value to 50% and also removed the SVG 1.1 sentence, so SVG 2 today draws the focal point at 50% when `fx` is missing, whatever `cx` says.

**Status.** Issue closed. These measurements are for asking to reopen it.

## Pages

| page | what it asks |
|---|---|
| [probe-1054-fx-focal-fallback.html](probe-1054-fx-focal-fallback.html) | Draws each case and compares it with references that differ only in the focal point: at `cx` (`cx="0.3" fx="0.3"`), at 50% (`cx="0.3" fx="0.5"`) and, for gradients using `href`, at the template's `fx` (`fx="0.7"`). Says which one matches, from a canvas read and from a difference view of the live frames. Also reads `fx.baseVal` and `fy.baseVal`. |

Controls: the references differ from each other; an explicit `fx="0.3"` matches "focal at cx" and `fx="0.5"` matches "focal at 50%"; `fx="70%"` reads back `70%`. The two script rows can only be judged by eye (an `img` does not run script).

## Results

From the files in [results/](results/), 2026-12-10. All runs passed their controls, and the eye agreed with the canvas on every row.

| case | Safari Technology Preview 257 | Firefox Nightly 164 | Chrome Canary 161 | SVG 2 today |
|---|---|---|---|---|
| `cx="0.3"`, no `fx` | cx | cx | cx | 50% |
| `cy="0.3"`, no `fy` | cy | cy | cy | 50% |
| template has `cx="0.3"`, no `fx` anywhere | cx | cx | cx | 50% |
| template has `cx="0.7"`, own `cx="0.3"`, no `fx` | cx (0.3) | cx (0.3) | cx (0.3) | 50% |
| script removes `fx` | cx | cx | cx | 50% |
| template has `fx="0.7"`, own `cx="0.3"` | template | template | template | template |
| `fx="foo"`, `fx=""`, `fy="foo"` | 50% | cx | cx | 50% |
| script sets `fx` to `"foo"` | 50% | cx | cx | 50% |
| template has `fx="0.7"`, own `fx="foo"` | 50% | template | template | template (#1228) |
| `fx.baseVal`, `fx.animVal`, `fy.baseVal` | 50% | 50% | 50% | 50% |

So every browser draws a missing `fx` at `cx`, as SVG 1.1 said, and every browser reads `fx.baseVal` as 50%, as resolved. For a value that fails to parse, Firefox and Chrome act as if `fx` were not written, and Safari uses the initial value. Chrome's handling of such values changed on 2026-12-07 (https://chromium-review.googlesource.com/c/chromium/src/+/6895256); Chrome stable was not measured.
