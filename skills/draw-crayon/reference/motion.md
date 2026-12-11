# Hand-drawn motion

Framework-free CSS and JS. In React, run the JS parts in an effect after mount (`getBBox` needs the SVG in the DOM) and use your existing popover or presence component for mount and exit.

## Timing table

All values are from the frame-verified reference. `--ease-out: cubic-bezier(.22, 1, .36, 1)`, `--ease-in-out: cubic-bezier(.65, 0, .35, 1)`. If the project already has motion tokens, map these onto the nearest ones instead of adding new tokens.

| Motion | Duration | Delay | Easing | Notes |
|---|---|---|---|---|
| popover entrance | 320 ms | 0 | ease-out | opacity 0→1, scale .96→1, 6 px slide from the trigger side, origin at the trigger |
| masked growth (stem) | 300 ms | 0 | ease-out | the link between trigger and drawing grows first |
| word text fades out | 320 ms | 0 | (.4, 0, .2, 1) | the real text turns transparent under the overlay |
| handwritten draw-on | 800 ms | 250 ms | ease-in-out | the crayon word |
| accent pieces on the word | 300 ms | 350 / 700 / 850 / 1000 ms | ease-out | 4 leaflets: one early, three close together near the end of the stroke |
| build-up piece ("place") | 183 ms | sweep | ease-out | each piece |
| sweep across stage 0 | ~733 ms total | from 100 ms | – | delay = 100 + index/count × 733 ms + jitter(0–60 ms) |
| later stage start | – | 1000 / 1633 / 2267 ms | – | stage fades in over 200 ms `ease` |
| later-stage sweep | ~267 ms across the drawing | stage start + x/80 × 267 ms | – | jitter 0–50 ms |
| bloom | 233 ms | stage start + 83 ms + x/80 × 267 ms | ease-out | flowers, buds, wings: things that open |
| previous stage fades out | 117 ms | next stage start + 583 ms | ease | only after the new stage covers it |
| line boil | 1.1 s loop | always | discrete | 3 seeds |
| exit | 120 to 150 ms | 0 | ease-out | opacity (and the popover's scale back), never the build-up in reverse |

**Tempo constant.** The reference wrote its build-up at a comfortable speed and then multiplied every build-up number by one constant (`S = 1/3`). Keep one `S` in your code too: set `S = 1` to watch the build-up slowly while tuning, then set it back.

**Why these break the usual 300 ms UI limit.** The draw-on and the build-up are explanatory, delight-tier motion that plays once per hover; the parts the user waits on (popover 320 ms, exit 120 ms) stay fast. The total stays under 3 s.

## Draw-on (strokes)

```css
.draw { stroke-dasharray: 1 2; stroke-dashoffset: 1; animation: draw 800ms var(--ease-in-out) 250ms forwards; }
@keyframes draw { to { stroke-dashoffset: 0; } }
```

```html
<path class="draw" pathLength="1" d="…" fill="none" stroke="#588823" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
```

`pathLength="1"` normalises the dash maths, so one rule works for every path whatever its length. Keep the gap at 2: with `stroke-dasharray: 1`, the next dash starts exactly at the path's end, and a round cap paints a dot there before the line draws. The direction of the path is the direction of the pen: author lettering in writing order.

**Lettering from a font instead of a path** (any text, no path authoring): stroke the text outline, then fade the fill in once the outline is done.

```html
<svg class="word" aria-hidden="true">
  <text y="21" fill="none" stroke="#2a5ca8" stroke-width=".5"
        style="stroke-dasharray:60; stroke-dashoffset:60; animation: draw 700ms var(--ease-in-out) 300ms forwards">Engineer</text>
  <text y="21" fill="#2a5ca8" style="animation: fade-in 350ms var(--ease-out) 900ms both">Engineer</text>
</svg>
```

`text` has no `pathLength`, so the dash length is a fixed number (60 for an 8-letter word at 18 px). Raise it if the outline appears before the animation starts; lower it if the stroke idles at the end. A handwriting font (Caveat) pairs with the crayon filter at `wobble` 1.2 and no grain.

## Handwritten word overlay

The real text stays in the DOM for layout and screen readers, turns transparent, and an SVG of the same box draws over it.

```css
.role { position: relative; display: inline-block; transition: color .32s cubic-bezier(.4,0,.2,1), text-decoration-color .32s cubic-bezier(.4,0,.2,1); }
.role[data-state=open], .role[data-state=open]:hover { color: transparent; text-decoration-color: transparent; }
.role .word { position: absolute; inset: 0; width: 100%; height: 100%; overflow: visible; pointer-events: none; }
```

Size the overlay's viewBox to the word's box at its font size (the reference: `0 0 59 29` for "Design" at 18 px), mark it `aria-hidden="true"`, and keep the open-state rule more specific than any `:hover` colour rule, or the underline shows through.

## Masked growth (filled shapes that grow along a path)

A filled shape (a stem, a vine, a ribbon) cannot draw on. Reveal it through a mask whose stroke draws on along the shape's spine.

```html
<defs>
  <mask id="grow" maskUnits="userSpaceOnUse" x="40" y="90" width="110" height="40">
    <path class="draw" pathLength="1" d="M63.6 100C64.4 112 70 117.5 84 118.6C100 119.8 120 118.5 133 114.5"
          fill="none" stroke="white" stroke-width="8" stroke-linecap="round" style="animation: draw 300ms ease-out forwards"/>
  </mask>
</defs>
<g mask="url(#grow)"><path d="…filled stem…" fill="#588823" filter="url(#crayon-thin)"/></g>
```

Make the mask stroke wider than the shape (8 for a ~2.4-wide stem) so its round cap leads the growth.

## Build-up

Each piece drops 1.6 units (2 % of an 80 box) and scales from .9 while fading in. Order the pieces by a sweep you can name.

```css
@keyframes place { from { opacity: 0; transform: translateY(-1.6px) scale(.9); } to { opacity: 1; transform: none; } }
@keyframes bloom { 0% { opacity: 0; transform: scale(.1); } 55% { opacity: 1; transform: scale(1.03); } 100% { opacity: 1; transform: scale(1); } }
```

```js
const S = 1 / 3; // tempo constant
const jitter = (i, max) => { const v = 43758.5453 * Math.sin(12.9898 * i); return (v - Math.floor(v)) * max; }; // stable per index

// order: "x" sweeps left to right; "radial" grows from (cx, cy) outwards; "dom" follows paint order.
function buildUp(svg, { start = 0.3 * S, spread = 2.2 * S, order = "x", cx = 40, cy = 40 } = {}) {
  const pieces = [...svg.querySelectorAll("path, circle, ellipse")];
  const key = el => {
    const b = el.getBBox(), x = b.x + b.width / 2, y = b.y + b.height / 2;
    return order === "x" ? x : order === "radial" ? Math.hypot(x - cx, y - cy) : 0;
  };
  const keys = pieces.map(key), max = Math.max(...keys) || 1;
  pieces.forEach((el, i) => {
    el.style.transformBox = "fill-box";
    el.style.transformOrigin = "center";
    const t = order === "dom" ? i / pieces.length : keys[i] / max;
    el.style.animation = `place ${0.55 * S}s var(--ease-out) ${start + t * spread + jitter(i, 0.06)}s both`;
  });
}
```

`both` fill mode is required: it holds every piece invisible until its delay passes. The deterministic jitter keeps the sweep organic without changing between hovers.

## Bloom (things that open)

Flowers, buds and wings grow from their own centre with a 3 % overshoot. Group the shapes of one flower and give the whole group one origin, or the petals scale apart from each other.

```js
// group: the shapes of one flower. Origin at the group's centre, in the SVG's user units.
function bloom(group, delay) {
  const boxes = group.map(el => el.getBBox());
  const x0 = Math.min(...boxes.map(b => b.x)), x1 = Math.max(...boxes.map(b => b.x + b.width));
  const y0 = Math.min(...boxes.map(b => b.y)), y1 = Math.max(...boxes.map(b => b.y + b.height));
  for (const el of group) {
    el.style.transformBox = "view-box";
    el.style.transformOrigin = `${(x0 + x1) / 2}px ${(y0 + y1) / 2}px`;
    el.style.animation = `bloom ${0.7 * S}s cubic-bezier(.22,1,.36,1) ${delay}s both`;
  }
}
```

Starting from `scale(.1)` is deliberate and only for organic growth from a point. Interface elements enter from `scale(.9)` or larger.

Grouping without hand-marking: the reference treats every non-green shape as flower material, sorts by area, and lets smaller shapes join the first larger box their centre falls inside (±1.2 units). Marking groups by hand (`<g data-bloom>`) is simpler and more reliable for new art.

## Stage crossfade

Stack one `<div>` per stage (`position:absolute; inset:0; z-index: k`). Fade stage k in at its start (200 ms `ease`) and fade stage k−1 out 583 ms after stage k starts (117 ms `ease`), once the new stage covers it. Each stage repeats the pieces that persist, so the picture never has a hole.

```js
const E = [0, 3, 4.9, 6.8].map(v => v * S); // stage starts
stageEl.style.animation = [
  k > 0 && `fade-in ${0.6 * S}s ease ${E[k]}s both`,
  k < E.length - 1 && `fade-out ${0.35 * S}s ease ${E[k + 1] + 1.75 * S}s forwards`,
].filter(Boolean).join(", ") || "none";
```

## Exit

Exit is a 120 to 150 ms opacity fade of the overlay and popover, with the popover returning to `scale(.96)` and its 6 px offset. Remove the nodes after the fade. Never play the build-up backwards: a person moving away wants it gone. If the pointer re-enters during the exit, start a fresh build-up.

## Reduced motion

```js
const reduced = matchMedia("(prefers-reduced-motion: reduce)").matches;
```

With `reduced`: build the filter with `boil: false`, skip draw-on and build-up (render the final state), show only the last stage, and fade the popover in over 100 ms with opacity only.

## Hover gating

Open on hover only where hover is real (`(hover: hover)` and a wide viewport; the reference uses `(min-width: 1024px) and (hover: hover)`). Elsewhere, open on tap, close on a tap outside, and open on `:focus-visible` for keyboards. Mark the trigger with `aria-expanded`.
