# Snowline

*A3 landscape · indigo pigment line with a vermilion seal on warm cream cotton · one sheet, two pens*

## Statement

A mountain that nobody drew. Every mark on this sheet is one domino from an
exactly uniform random tiling of the Aztec diamond of order 240 (28,920
dominoes), sampled by domino shuffling. Only one of the four domino classes,
"north", is inked, and each domino becomes a single horizontal spine. Where the
tiling freezes into perfect brick courses, those spines weld into unbroken rules,
and that is the solid ruled summit. Inside the arctic circle the classes mix at
random, so the spines break apart into scattered dashes. That is the mist and the
lake. The jagged white channels just below the summit are where the frozen region
first breaks down, and they read as snow ridges and couloirs. No shading appears
anywhere in the process. The arctic circle theorem puts the snowline there, and
it is razor sharp because the theorem says it has to be.

I stretched the diamond 1.15× horizontally so the 90° apex settles into a
mountain's angle, and placed the circle's lower arc below the plot area. That
leaves the mist cut along one straight line, which reads as a far shoreline.
In the lower right, a 16 mm vermilion seal (the hanko of a woodblock print)
holds the same rule at order 8: a whole random tiling, every domino outlined.
At n = 8 nothing has frozen yet, so the seal is the mountain before it existed.

**Why this survived the cull.** The session started with the Arctic
generator's four stock looks (dissolve, horizon, brick, weave) and a
four-ink version with one colour per domino class. The four-colour version
turned to confetti in the liquid centre. The two-ink "peak plus reflection"
(north in indigo, south in pale blue-grey) closed into a symmetric lemon and
read as an emblem, not a place. A wider 2× stretch flattened the mountain into
a roof. Uncropped versions read as a grey teardrop, because the closed outline
of the circle kills the landscape. The view only snapped into place once the
diamond was big enough that its lower arc fell off the plot area, leaving a
peak, ridges, mist and a horizon. Six seeds were compared at orders 200–260.
Seed 19 at order 240 has the clearest ridge system: two long couloirs running
down from the snowline on either side of the summit.

## Materials

- **Paper:** A3 (297 × 420 mm), landscape. Warm cream 100% cotton hot-press,
  300 gsm (e.g. Arches Aquarelle Hot Press Natural White or Hahnemühle
  Museum Etching Cream; ≈ `#efe8d8`). It has to be hot-press: dashes this
  short skip on cold-press tooth.
- **Pen 1, line:** indigo pigment fineliner, **0.3 mm**, ≈ `#1f2f4f`
  (Sakura Pigma Micron 03 Blue-Black, or a 0.3 Rotring Isograph loaded with
  Rohrer & Klingner indigo drawing ink).
- **Pen 2, seal:** vermilion pigment fineliner, **0.3 mm**, ≈ `#d2452b`
  (Pigma Micron 03 Red, or a Uni Pin 03 in vermilion).
- **Wash (optional, recommended):** Daniel Smith Indigo watercolour or Payne's
  Grey, very dilute, plus a 40 mm hake brush. Also low-tack drafting tape and a
  board to stretch the sheet on.

## Process

1. **(Optional) bokashi sky.** Do this the day before plotting. Tape the
   sheet to a board on all four sides. Dampen the top third evenly with clean
   water. Lay a very pale indigo wash (about 1 part paint to 30 parts water) along
   the top edge only, then tilt the board so the wash grades to nothing by
   about 70 mm down. The apex sits at 45 mm, so the summit tip should just break
   through the last of the tone. Leave it to dry flat and taped for at least
   12 hours, then lay it under a weighted board so it's dead flat for the plot.
   Skip this step and the piece stands as pure line.
2. Fix the sheet to the plotter bed in landscape, with the 420 mm edge along X.
   Home the pen to the sheet's top-left corner. Both SVGs are full-page A3
   with the same origin, so registration is automatic as long as the sheet
   doesn't move between pens.
3. **Plot `snowline-layer-1-indigo.svg`** with the 0.3 mm indigo pen: 3,562
   strokes, about 24 m of ink line. The summit rules sit about 0.8 mm apart,
   so use a moderate speed and let the pen settle on pen-down. If the pen
   starts to run dry in the solid summit, pause and swap pens. A
   faded rule there shows more than anywhere else.
4. Let it dry for 10 minutes (pigment ink, but the summit is dense).
5. **Plot `snowline-layer-2-vermilion.svg`** with the 0.3 mm vermilion pen.
   This draws the seal in the lower-right corner: 248 domino outline segments
   plus a double-ruled 16 mm border.
6. Remove the sheet and erase nothing. Sign and number in pencil under the
   seal, e.g. *Snowline · AD(240) · s19 · 1/10*.
7. **Presentation:** float-mount it in a deep white or pale oak frame with 50 mm of
   air on every side, so the paper edge shows. Don't use a window mat: the
   horizon line sits 42 mm above the bottom edge on purpose.

## Plot settings

| | |
|---|---|
| Paper | A3, landscape, 420 × 297 mm |
| Plot area | 20 mm margin left / right / top, 42 mm at the bottom (the horizon) |
| Layer 1 | `snowline-layer-1-indigo.svg`, 0.3 mm, indigo, 3,562 strokes, ≈ 24 m of line |
| Layer 2 | `snowline-layer-2-vermilion.svg`, 0.3 mm, vermilion, 250 strokes |
| Order | indigo first, then vermilion |

## Reproduction

The Arctic generator has no CLI command yet, so a scratch script drives core.
From the repo root, after `pnpm install && pnpm build`, save the block below as
`snowline.mjs` and run `node snowline.mjs concept-brainstorming/2026-12-12-0611`.
It writes both layer SVGs byte-for-byte; two runs were verified to give
identical output. It also writes `_combined.svg` (cream background, both inks),
which is how the preview was made:
`node scripts/svg-to-png.mjs <dir>/_combined.svg <dir>/preview.png --width 2000`.
That file was deleted afterwards and isn't part of the folder.

Seeds: tiling **19**, order **240** (peak); tiling **19**, order **8** (seal).

```js
// snowline.mjs — run from the repo root after `pnpm build`:
//   node snowline.mjs <outDir>
// Writes snowline-layer-1-indigo.svg and snowline-layer-2-vermilion.svg (A3 landscape).
import { writeFileSync } from 'node:fs';
import { resolve } from 'node:path';
const core = await import(resolve('packages/core/dist/index.js'));
const { generateArctic, toSVG, orderPlot } = core;
const OUT = process.argv[2] ?? '.';

const K = 10;                          // px per mm
const W = 420 * K, H = 297 * K;        // A3 landscape
const CLIP = { x0: 20 * K, x1: W - 20 * K, y0: 20 * K, y1: H - 42 * K };
const PEN = 0.3 * K;

// ---- Layer 1: the peak — north class of a uniform AD(240) tiling, seed 19 ----
const S = 400 * K, SX = 1.15, APEX_Y = 45 * K;
const tiling = generateArctic({ width: S, height: S, margin: 0, preset: 'dissolve',
  order: 240, seed: 19, wobble: 0.35 * K / 3.78 });
const peak = [];
for (const l of tiling.lines) {
  const pts = l.points.map((p) => ({ x: W / 2 + (p.x - S / 2) * SX, y: APEX_Y + p.y }));
  let cur = [];
  const flush = () => { if (cur.length > 1) peak.push({ points: cur, layer: 'indigo' }); cur = []; };
  for (const p of pts) {
    if (p.y < CLIP.y0 || p.y > CLIP.y1) { flush(); continue; }
    const q = { x: Math.min(CLIP.x1, Math.max(CLIP.x0, p.x)), y: p.y };
    if (p.x < CLIP.x0 || p.x > CLIP.x1) { if (cur.length) { cur.push(q); flush(); } else cur.push(q); continue; }
    cur.push(q);
  }
  flush();
}
const keep = peak.filter((l) => Math.hypot(l.points.at(-1).x - l.points[0].x, l.points.at(-1).y - l.points[0].y) > 2);

// ---- Layer 2: the seal — every domino of a uniform AD(8) tiling, seed 19, in a 16 mm box ----
const SEAL = 16 * K;
const sx0 = CLIP.x1 - SEAL, sy0 = H - 20 * K - SEAL;
const seal = generateArctic({ width: SEAL, height: SEAL, margin: 1.2 * K, preset: 'brick',
  order: 8, seed: 19, wobble: 0 });
const sealLines = seal.lines.map((l) => ({ points: l.points.map((p) => ({ x: p.x + sx0, y: p.y + sy0 })), layer: 'vermilion' }));
for (const inset of [0, 0.4 * K]) {      // double-ruled seal border, two passes of one pen
  const a = sx0 + inset, b = sy0 + inset, c = sx0 + SEAL - inset, d = sy0 + SEAL - inset;
  sealLines.push({ points: [{ x: a, y: b }, { x: c, y: b }, { x: c, y: d }, { x: a, y: d }, { x: a, y: b }], layer: 'vermilion' });
}

const svgOpts = { strokeWidth: PEN, physicalWidth: '420mm', physicalHeight: '297mm' };
const l1 = orderPlot({ lines: keep, width: W, height: H, seed: 19 });
const l2 = orderPlot({ lines: sealLines, width: W, height: H, seed: 19 });
writeFileSync(`${OUT}/snowline-layer-1-indigo.svg`, toSVG(l1, { ...svgOpts, strokeColor: '#1f2f4f' }));
writeFileSync(`${OUT}/snowline-layer-2-vermilion.svg`, toSVG(l2, { ...svgOpts, strokeColor: '#d2452b' }));
writeFileSync(`${OUT}/_combined.svg`, toSVG({ lines: [...l1.lines, ...l2.lines], width: W, height: H, seed: 19 },
  { ...svgOpts, includeBackground: true, backgroundColor: '#efe8d8', layerColors: { indigo: '#1f2f4f', vermilion: '#d2452b' } }));
let travel = 0; for (const l of l1.lines) for (let i = 1; i < l.points.length; i++) travel += Math.hypot(l.points[i].x - l.points[i-1].x, l.points[i].y - l.points[i-1].y);
console.log('layer1 strokes', l1.lines.length, 'ink m', (travel / K / 1000).toFixed(1), 'layer2 strokes', l2.lines.length);
```

## Wishes

- **A `flow-lines arctic` CLI command** with `--split-layers`. This piece
  needs a scratch script only because Arctic is core-only.
- **Anisotropic fit / page placement for Arctic** (`stretchX`, `offsetY`,
  `clip`). The whole composition is "the diamond larger than the sheet,
  stretched, with its lower arc cropped off". It's a common move: treat a
  generator's output as a view, not an object.
- **A probabilistic edge fade for clipped work.** Thinning strokes over the last
  ~15 mm before a clip line would let the mist dissolve instead of meeting a
  ruled horizon. Here the hard edge happens to read as a shoreline, but
  elsewhere it would be a cut.
