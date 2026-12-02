# svgwg#1232: viewBox and preserveAspectRatio as presentation attributes for object-view-box, object-fit and object-position

Issue: https://github.com/w3c/svgwg/issues/1232
Spec: https://w3c.github.io/svgwg/svg2-draft/painting.html#MarkerElement

The CSS WG resolved that `viewBox` and `preserveAspectRatio` become presentation attributes that map to `object-view-box`, `object-fit` and `object-position`. At the SVG WG call of 2026-12-01 ([minutes](https://www.w3.org/2026/12/01-svg-minutes.html)) Robert Longson asked how this works for `marker`, which has no viewBox by default and whose size comes from `markerWidth` and `markerHeight`, which are not CSS properties.

**Status.** Not resolved.

## Page

| page | what it asks |
|---|---|
| [probe-1232-f-markers.html](probe-1232-f-markers.html) | 17 markers, each drawn as an SVG image into a canvas and read back as pixels: how `viewBox` and `preserveAspectRatio` fit and clip a marker today, whether `object-fit`, `object-position` and `object-view-box` set by CSS on `marker` do anything, and whether SMIL `<set>` of `viewBox` and `preserveAspectRatio` works. |

Controls: a marker with and without `viewBox` give different results; the same marker drawn twice gives the same result.

## Results, 2026-12-02

From the files in [results/](results/). Chrome Canary 160, Firefox Nightly 163 and Safari Technology Preview 257 pass the controls. Chrome and Safari Technology Preview give the expected result in all 17 cases, Firefox in 8.

| | Chrome Canary 160 | Safari Technology Preview 257 | Firefox Nightly 163 |
|---|---|---|---|
| fitting: no `viewBox` (content not fitted), `viewBox` with `meet`, `slice`, `none` | as SVG 2 | as SVG 2 | as SVG 2 |
| clip with a `viewBox` whose shape differs from the marker box | marker box | marker box | the `viewBox` rectangle |
| `object-fit`, `object-position`, `object-view-box` on `marker` | no effect | no effect | no effect |
| SMIL `<set>` of `viewBox` or `preserveAspectRatio` | applied | applied | applied |

Example of the clip row, marker box 40 x 20, `viewBox="0 0 10 10"` (scale 2): Chrome and Safari Technology Preview show a 40 x 20 area, Firefox a 20 x 20 one. SVG 2: "an implicit clipping path is established at the bounds of the SVG viewport", the viewport being `markerWidth` × `markerHeight`.
