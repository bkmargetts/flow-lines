# Mirror Lake (No Mountain)

*A3 portrait · two pens · one random domino tiling (Aztec diamond, order 110, seed 23)*

## Statement

The first thing you see is a landscape: a dark peak with a broken ridgeline
crossing it, mist below the ridge, and a paler copy of the peak hanging upside
down in still water. None of it was drawn. The sheet is one uniformly random
tiling of an Aztec diamond by 12,210 dominoes, sampled exactly by domino
shuffling. Two of the four domino orientations are inked: north-facing
dominoes in a deep indigo, south-facing ones in a pale blue-grey.

The *arctic circle theorem* is what turns that into a landscape. Near the
diamond's top corner the north dominoes freeze into perfect brick courses,
and their spines weld into long unbroken rules: the solid peak. Near the
bottom the south dominoes do the same thing in the pale ink: the reflection.
Inside an exact (but invisible) circle the tiling stays disordered, so both
inks break into interleaved dashes, dark near the top and pale near the bottom,
with no shading code anywhere. The ragged "ridgeline" where the peak meets the
mist is the edge of the frozen region. It is different for every seed and is the
one thing about the piece I can't predict. Seed 23 was kept because its
ridge has a small summit just off-centre, which makes the eye read *mountain*
before it reads *diagram*.

What I'm drawn to is that it works the way a real reflection does in ink
work. The reflection is the same structure in a lighter value, broken where the
water moves. Here the "water" is entropy, and it is the theorem that puts the
reflection in the lighter ink. Pen-and-ink landscapes hold the reflection back
as a quieter copy of the subject. This one does it because combinatorics
forces it to.

**Why this survived the cull.** This session's ~20 renders covered all four
arctic presets (`dissolve`, `horizon`, `brick`, `weave`), orders 100–150, and
nine seeds. `brick` and `weave` were even grey textures: honest, but nothing
to look at. Order 150 pushed the dashes below what the eye resolves at A3,
so the mist became a flat grey. A single ink (`dissolve`) gave the strongest
mass but no story. Indigo with sienna for the reflection read as a pretty
maths figure. Indigo with a *pale version of itself* read as a place.

## Materials

- **Paper:** A3 (297 × 420 mm) hot-pressed cotton watercolour paper,
  300 gsm, natural/warm white (e.g. Arches Aquarelle Hot Press *Natural
  White*, ≈ `#f3efe6`). Hot press is required: the dashes are ~2 mm long
  and cold-press tooth would break them.
- **Pen 1, the peak:** Sakura Pigma Micron 03 (0.3 mm), **Blue-Black**,
  ≈ `#1b2a4a`. Pigment, waterproof once dry.
- **Pen 2, the reflection:** Copic Multiliner 0.3 mm, **Cool Gray**
  (pale blue-grey), ≈ `#93a9bd`. Pigment, waterproof. If you can't get it,
  use any *pale, cool* 0.3 mm pigment liner. Contrast matters more than
  the exact hue: the reflection must read clearly lighter than the peak.
- **Optional wash:** Winsor & Newton Payne's Grey watercolour, diluted to
  a barely-there tint (about 1 part paint : 40 parts water), and a 1"
  flat wash brush. 19 mm low-tack masking tape.
- **Mount:** float-mount on white mount-board in a deep box frame,
  with a 5 cm reveal.

## Process

1. Tape the sheet to the plotter bed at all four corners in **portrait**
   orientation. Don't move it between passes: both layers share one
   registration, and the middle third interleaves the two inks dash by dash.
2. **Pass 1: `artwork-layer-1-peak.svg`** with the Blue-Black 03.
   Speed: moderate (≈ 25 mm/s pen-down), so the long rules near the apex
   don't skip. 1,430 strokes.
3. Let it dry for **10 minutes**.
4. **Pass 2: `artwork-layer-2-reflection.svg`** with the Cool Gray
   Multiliner, same speed. 1,443 strokes. Pen-down travel per pass is
   ~10 m and pen-up travel is short (`orderPlot` reorders within each layer).
5. Leave it for **at least 1 hour** so both pigment inks are fully waterproof.
6. *(Optional: "lake")* Run masking tape across the sheet exactly at the
   diamond's widest point (**210 mm from the top edge**), covering the
   upper half. Lay one flat, very pale Payne's Grey wash from the tape down
   to about 330 mm, keeping the brush strokes horizontal. Let it fade out
   with clean water at the bottom edge rather than stopping on a hard line. Dry
   flat and lift the tape slowly at a low angle. The wash should be *barely*
   visible: a cooler air in the lower half, not a colour block. Skip it if
   in doubt; the piece stands without it.
7. Sign in pencil, lower right, under the reflection's tip. Float-mount.

## Plot settings

| | |
|---|---|
| Paper | A3, portrait, 297 × 420 mm |
| Margin | 30 mm (the diamond is 237 mm wide, centred) |
| Pen widths | 0.3 mm both layers (SVG stroke 1.2 px at 4 px/mm) |
| Layers | 2 (`domino-n` → peak, `domino-s` → reflection) |
| Lattice pitch | ≈ 1.08 mm between rules (comfortable for 0.3 mm) |

`artwork.svg` is the combined two-colour reference (both layers, preview
inks). Plot the two `artwork-layer-*.svg` files, not this one.

## Reproduction

From the repo root, after `pnpm install && pnpm build`, save the script
below as `mirror-lake.mjs` and run `node mirror-lake.mjs <out-dir>`. It
writes all three SVGs byte-for-byte. The preview comes from
`node scripts/svg-to-png.mjs <out-dir>/artwork.svg <out-dir>/preview.png --width 1600 --background '#f3efe6'`.

```js
// Run from the repo root after `pnpm install && pnpm build`:
//   node final.mjs <out-dir>
import { writeFileSync } from 'node:fs';
import { join, resolve } from 'node:path';
const { generateArctic, toSVG } = await import(resolve('packages/core/dist/index.js'));

const out = process.argv[2];
const PX = 4;                        // px per mm
const W = 297 * PX, H = 420 * PX;    // A3 portrait
const res = generateArctic({
  width: W, height: H, margin: 30 * PX,
  seed: 23, preset: 'horizon', order: 110,
});
const pen = 0.3 * PX;                // 0.3 mm nib
const svgOpts = { physicalWidth: 297, physicalHeight: 420, strokeWidth: pen };
const pick = (layer) => ({ ...res, lines: res.lines.filter((l) => l.layer === layer) });

writeFileSync(join(out, 'artwork-layer-1-peak.svg'), toSVG(pick('domino-n'), svgOpts));
writeFileSync(join(out, 'artwork-layer-2-reflection.svg'), toSVG(pick('domino-s'), svgOpts));
writeFileSync(join(out, 'artwork.svg'), toSVG(res, {
  ...svgOpts,
  layerColors: { 'domino-n': '#1b2a4a', 'domino-s': '#93a9bd' },
}));
const n = res.lines.filter((l) => l.layer === 'domino-n').length;
console.log('strokes', res.lines.length, 'peak', n, 'reflection', res.lines.length - n);
```

SHA-256 of the committed SVGs (for verification):

```
8064b7f1a5797c66699eff4c77795580785422d608afb0533b427b48a49420ba  artwork-layer-1-peak.svg
e1644e29e3fad9c82f7f76f4239051590357266cd3b5bd61805af5d3331bc93b  artwork-layer-2-reflection.svg
0250564c59cef58793a8654516e9145df8eb2f8cee61263b2b6f9abb3af1ef6e  artwork.svg
```

## Wishes

- **`arctic` on the CLI** (`flow-lines arctic --preset horizon --order 110
  --split-layers`). Today it is core-only, so this piece needs a scratch
  script.
- **A density knob for the liquid region.** I'd like to thin the disordered
  middle (e.g. skip a seeded fraction of isolated, non-welded spines), so
  the "mist" could open into more paper without touching the frozen
  masses. That gives a real three-value structure: solid, air, pale.
- **Per-class spine offset**, to plot the reflection layer with a
  deliberate sub-millimetre horizontal shimmer (a ripple), without
  having to post-process the lines.
