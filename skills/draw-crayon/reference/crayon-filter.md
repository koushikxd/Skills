# Crayon filter

One SVG filter, four layers. Parameters are the reference's own values.

```js
// id: unique per page. wobble: displacement in user units. grain: paper tooth on/off. boil: animate the wobble.
function crayonFilter(id, { wobble = 3.5, grain = true, boil = true } = {}) {
  const boilAnim = boil
    ? `<animate attributeName="seed" values="2;6;11" dur="1.1s" calcMode="discrete" repeatCount="indefinite"/>`
    : "";
  const paint = grain
    ? `<feTurbulence type="fractalNoise" baseFrequency="0.95 0.32" numOctaves="2" seed="13" result="tooth"/>
       <feColorMatrix in="tooth" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 -3.2 2.2" result="toothA"/>
       <feComposite in="wobbly" in2="toothA" operator="in" result="grainy"/>
       <feComponentTransfer in="wobbly" result="under"><feFuncA type="linear" slope="0.72"/></feComponentTransfer>
       <feMerge result="painted"><feMergeNode in="under"/><feMergeNode in="grainy"/></feMerge>`
    : `<feMerge result="painted"><feMergeNode in="wobbly"/></feMerge>`;
  return `<filter id="${id}" x="-8%" y="-8%" width="116%" height="116%" color-interpolation-filters="sRGB">
    <feTurbulence type="fractalNoise" baseFrequency="0.028" numOctaves="2" seed="2" result="wob">${boilAnim}</feTurbulence>
    <feDisplacementMap in="SourceGraphic" in2="wob" scale="${wobble}" xChannelSelector="R" yChannelSelector="G" result="wobbly"/>
    ${paint}
    <feTurbulence type="fractalNoise" baseFrequency="0.014" numOctaves="3" seed="5" result="mottle"/>
    <feColorMatrix in="mottle" type="matrix" values="0.4 0 0 0 0.72  0.4 0 0 0 0.72  0.4 0 0 0 0.72  0 0 0 0 1" result="tone"/>
    <feBlend in="painted" in2="tone" mode="multiply" result="toned"/>
    <feComposite in="toned" in2="painted" operator="in"/>
  </filter>`;
}
```

Use it as `<g filter="url(#id)">` inside the SVG, or as CSS `filter: url(#id)` on an HTML wrapper with the filter defined in a hidden `<svg width="0" height="0">`.

## What each layer does

| Layer | Primitives | Effect | Knob |
|---|---|---|---|
| wobble | `feTurbulence` 0.028 → `feDisplacementMap` | edges waver like a hand-held line | `scale` = `wobble` |
| line boil | `<animate attributeName="seed" values="2;6;11" dur="1.1s" calcMode="discrete">` | the wobble pattern jumps every ~367 ms | off for reduced motion |
| tooth | `feTurbulence` 0.95×0.32 (streaky, horizontal) → alpha matrix `-3.2, 2.2` | crayon skips over paper grain; base layer kept at 72 % alpha underneath | `grain` |
| mottle | `feTurbulence` 0.014 → grey 0.72 to 1.12 → `multiply` | uneven pressure, faint light and dark patches | leave as is |

The final `feComposite operator="in"` clips the mottle back to the painted shape, so the texture never spills onto the background.

## Strength by use

The reference uses three settings. `wobble` is in the art's own user units, so the same number looks stronger on a small viewBox rendered large.

| Use | viewBox, rendered size | wobble | grain |
|---|---|---|---|
| filled illustration | 80×80 at 96 to 120 px | 3.5 | on |
| thin filled stem or vine | 120×120 at 120 px | 1.6 | off |
| handwritten word (2.4 stroke) | 59×29 at text size (~18 px) | 1.2 | off |

Grain on thin strokes eats them; keep it for fills. If text turns illegible, lower `wobble` before anything else.

## Gotchas

- **Filter ids are global to the page.** Two components with `id="crayon"` share one filter, and the second one's settings are ignored. Suffix each id (React: `useId()` with non-alphanumerics stripped).
- **The filter region is the bounding box plus 8 %.** Art that animates outside its box (a scale overshoot, a piece dropping in) gets clipped at the region edge. Widen `x/y/width/height` if edges get cut.
- **One filter per drawing, on the wrapper.** It renders once per frame for the whole group, and every piece shares the same paper texture.
- **Cost.** Filters re-rasterise every frame while anything under them animates. Keep filtered art small (under ~200 px) and limit it to one or two animating at once. The boil alone repaints at about 3 fps, which is cheap.
- **Dark mode.** The mottle multiplies towards grey, which muddies light-on-dark art. For dark backgrounds, drop the mottle layers (end on `painted`) or brighten the palette.
