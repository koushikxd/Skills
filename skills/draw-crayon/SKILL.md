---
name: draw-crayon
description: Hand-drawn SVG illustrations and lettering that look made with crayon and move like a sketchbook. Use when asked to draw a hand-drawn, crayon, sketchy or doodle-style SVG (a butterfly, a plant, an icon), to make headings or words look handwritten or write themselves in, or to add a hover reveal where an illustration sketches or grows into place.
disable-model-invocation: true
---

# Hand-drawn SVG

Crayon-textured SVG art and lettering with sketchbook motion: strokes that draw themselves on, pieces that pop into place in a sweep, flowers that bloom, and lines that boil. Every number here comes from a shipped, frame-verified reference (a portfolio hover where the word "Design" rewrites itself in crayon and a bouquet grows beside it). Use the numbers as they are, then tune by eye.

Three leading words carry the look. Hold onto them:

- **Crayon**: one SVG filter that wobbles the edges, adds paper *tooth* (grain) and a faint tonal mottle. The art itself stays clean; the crayon filter makes it hand-made.
- **Build-up**: a drawing appears piece by piece, each piece popping in with a tiny drop, the order sweeping across the drawing.
- **Line boil**: the wobble jumps between three noise seeds on a slow loop, so still lines look alive, like hand-drawn animation frames.

## Steps

### 1. Gate the motion

Hand-drawn motion is a delight effect. It belongs on rare or first-time moments: a hover easter egg, a hero heading on first view, an empty state, an onboarding card. For anything a person triggers tens of times a day, ship the static crayon art and skip the motion. Name the purpose in one word (delight, explanation) before writing motion code.

Done when: you can state the frequency tier and the purpose in one line, or you have decided the art ships static.

### 2. Draw the art

Draw on an **80×80 viewBox** for illustrations (word-sized boxes for lettering, e.g. `0 0 59 29`). The look:

- **Flat fills only.** No gradients, no opacity, no strokes on filled shapes. Shading is separate shapes in a darker or lighter tone of the same hue.
- **Every leaf, petal, wing and spot is its own closed `<path>`, `<circle>` or `<ellipse>`.** Separate shapes are what build-up animates; one merged path cannot sweep.
- **3 to 5 tones per hue**, from a deep shade to a pale highlight (greens in the reference run `#48801E #578F20 #689D23 #A2C364 #B6CE8A`). Add saturated accents sparingly and small white dots as highlights.
- **Organic geometry.** Uneven curves, slightly asymmetric pairs, no perfect circles on large shapes, coordinates to two decimals. Mirror a shape and then nudge it so the halves differ.
- **Strokes are for lines that should draw on** (lettering, stems, antennae, outlines of a sketch): `fill="none"`, `stroke-linecap="round"`, `stroke-linejoin="round"`, `pathLength="1"`.
- **Paint order is depth order.** Back pieces first, highlights last. For a drawing that grows in rounds (stems, then buds, then flowers), split it into **stages**: one `<svg>` per stage, each a complete picture, stacked.
- **Single-stroke lettering**: write the word as one or a few open stroked paths that follow pen order (left to right, top to bottom within a letter), with a cursive connector where letters join. Stroke width about 2.4 in a 29-unit-tall box.

Done when: the drawing reads clearly with the filter off, every animatable part is a separate shape, and each stroke that will draw on has `pathLength="1"`.

### 3. Apply the crayon filter

Copy the filter from [reference/crayon-filter.md](reference/crayon-filter.md) and pick its strength from the table there: `wobble` scales with how large the art renders, and grain belongs on filled illustrations but not on thin lettering. Put the filter on a wrapper `<g>` or `<div>`, not on each piece. Filtering each piece costs one filter pass per shape and breaks the shared texture.

Done when: edges waver, fills show paper tooth, and lettering stays legible at its rendered size.

### 4. Animate

Build each motion from [reference/motion.md](reference/motion.md), which holds the code and the timing table: draw-on, handwritten word overlay, masked growth, build-up, bloom, stage crossfade, line boil, popover entrance, exit, reduced motion. Combine them in this order of attention: the thing the user pointed at reacts first (within 0 to 250 ms), the illustration builds after, and the slow details (blooms, boil) come last.

Done when: every piece has an entrance, everything has settled by about 3 s, exit takes 120 to 150 ms, and `prefers-reduced-motion: reduce` shows the finished art with a plain fade and no boil.

### 5. Verify by looking

Render the result in a browser and look at frames, not just the end state: screenshot at about 0.1 s, 0.4 s, 1 s and the settled state (slow it down by multiplying the tempo constant from `motion.md`, or step it in the DevTools animation panel). Check each of these:

- The sweep has a direction you can name (left to right, centre out).
- No piece appears from nothing at full size, and no piece pops after the drawing looks finished.
- The crayon texture is visible at the final size, and the boil reads as a gentle shimmer, not shaking.
- Hover out mid-animation exits cleanly.

Done when: all four checks pass on the frames you looked at.

## Examples

Five complete, original, framework-free pages. Pick the one closest to the task and use it as a **blueprint**: copy its structure (filter on the wrapper, separate shapes, timing, exit, reduced motion), then draw new art for the task.

| Example | Approach | Blueprint for |
|---|---|---|
| [butterfly.html](examples/butterfly.html) | hover popover: a handwritten word draws on, a butterfly builds up from the body outward | a word or link that reveals a drawing on hover |
| [word.html](examples/word.html) | animated text: a whole sentence set in a handwriting font under the crayon filter grows in left to right with two vines framing each line; leaves and flowers bloom on the vines and on the letters, placed by reading where the letters render, so any sentence and any wrap works | a heading or sentence that grows in as crayon |
| [mug.html](examples/mug.html) | no text: builds bottom to top once when scrolled into view, then steam draws on and boils; two filter strengths in one SVG | an empty state or a standalone illustration |
| [sunflower.html](examples/sunflower.html) | timelapse: four stacked stages (sprout, leaves, bud, flower), one stem that keeps growing, leaves that unfurl from the stem, a flower that opens in rings; replay button | a drawing that grows in rounds |
| [check.html](examples/check.html) | mini: a 40 px icon, CSS only, the filter written into the SVG, strokes that draw on in sequence | a small icon-sized moment such as a success or a badge |

Open one in a browser to watch it run.
