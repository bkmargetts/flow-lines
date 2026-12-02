# Center Diamond

*Four opaque inks and an ivory running stitch on black card. 290 × 290 mm, trimmed from A3.*

![preview](preview.png)

## Artist statement

The Lancaster Amish *Center Diamond* is one of the most severe designs in
American quiltmaking — a diamond set in a square, an inner border, a wide
outer border, four corner blocks, all in saturated wool on a dark ground.
When the Whitney showed Amish quilts beside colour-field painting in 1971,
people were startled that women who had never seen a Rothko had arrived at
the same place by piecing cloth.

This quilt keeps every rule of that layout, but its centre was pieced by
chance. The diamond is an Aztec diamond of order 36, filled with 1,332
dominoes drawn *exactly uniformly at random* from every possible tiling —
the repo's new `arctic` generator, which nobody had used in a studio
session yet. Each domino becomes one strip of "fabric" in one of four
inks, chosen by which way it lies and which corner its class belongs to.

Then the arctic circle theorem happens, and nothing in the code asked for
it: the four tips of the diamond freeze into perfectly ordered brick
courses — cherry rules at the top, blue at the bottom, green and violet
standing upright at the sides — while inside an invisible circle the
pieces stay a molten patchwork of all four colours. The quilter's
discipline and the scrap-bag's disorder sit in the same block, and the
boundary between them is a circle drawn by combinatorics.

What survived the cull: the generator's own presets (a single-ink
*dissolve*, the four-ink *weave* at orders 60–200) were handsome but read
as diagrams — at high order the liquid centre becomes four-colour mud.
Dropping the order to 36 made each domino a legible 5.4 mm strip, and
the moment the strips were big enough to read as *pieces*, the drawing
turned into cloth. Everything else — borders, corner blocks, quilting —
is ruled on the same 2.7 mm pitch as the dominoes, so the whole sheet is
"one weight of fabric". Seeds 1–6 were compared; seed 2 has the most
lopsided, alive liquid region (the green side bites deep into the centre).

## Materials

- **Paper:** black card, 300–350 gsm, smooth (e.g. Canson Mi-Teintes
  Touch is too toothy — prefer Fabriano Elle Erre *Nero* 220 gsm or
  Stonehenge *Black* 250 gsm), one **A3 sheet (297 × 420 mm)**, trimmed
  to a 290 mm square after plotting.
- **Inks** (Posca PC-1MR, 0.7 mm pin tip — opaque pigment, stays bright on black):
  | SVG | Posca colour | Preview hex | Draws |
  |---|---|---|---|
  | `ink-1-cherry` | Red | `#d03a4c` | north frozen tip + inner border (3 mitred rings) |
  | `ink-2-blue` | Blue | `#4a6cc4` | south frozen tip + four corner blocks |
  | `ink-3-green` | Green | `#2f9a74` | east frozen tip |
  | `ink-4-violet` | Violet | `#8a55b0` | west frozen tip + outer border |
  | `ink-5-thread` | — Sakura Gelly Roll 05 **white** (0.5 mm gel) | `#e9dfc6` | running-stitch quilting in the four dark triangles |
- Low-tack drafting tape, a steel rule and a sharp blade for trimming,
  scrap black card for test strokes.

## Process

1. Tape the A3 black sheet in portrait at the plotter origin (all SVGs are
   full A3 portrait pages; the quilt square sits 3.5 mm from the left edge
   and 20 mm from the top). Do not move the sheet until step 7.
2. Shake each Posca hard and prime it on scrap until the tip runs evenly —
   a dry start shows as grey lines on black.
3. Plot `center-diamond-ink-4-violet.svg` (Violet). Slow speed (~60 % of
   your usual); Posca needs time to lay an opaque line.
4. Plot `center-diamond-ink-3-green.svg` (Green).
5. Plot `center-diamond-ink-2-blue.svg` (Blue).
6. Plot `center-diamond-ink-1-cherry.svg` (Red). No strokes of different
   inks overlap anywhere, so no drying wait is needed between pens —
   just swap. (Order is chosen so the most-used pen goes first, before
   any risk of the sheet shifting.)
7. Let the sheet dry 15 min, then plot `center-diamond-ink-5-thread.svg`
   with the white Gelly Roll — 1,092 short dashes, the quilting. Gel ink
   blobs if the pen lingers; use fast pen-down/up and normal speed.
8. Dry 1 h. Trim to the 290 mm square: the outermost rules of the border
   sit 12.7 mm inside the square on every side, so measure **12.7 mm
   outward** from the outermost violet/blue lines and cut.
9. Present float-mounted on a black mount board in a deep box frame, so
   it hangs like a small quilt rather than a print. Sign in white gel on
   the reverse.

## Plot settings

- Page: A3 portrait (297 × 420 mm); artwork 290 × 290 mm at (3.5, 20) mm.
- Pens: 0.7 mm (Posca PC-1MR) × 4 inks; 0.5 mm white gel for the thread.
- Pitch of every rule: 2.7 mm (one Aztec lattice unit). Diamond 194.4 mm
  tip to tip; inner border 8.1 mm; outer border 27 mm.
- Strokes: violet 197, green 165, blue 219, cherry 166, thread 1,092.
  Strokes are reordered (`orderPlot` inside the generator) but never
  chained, so domino corners stay crisp.
- `center-diamond-composite.svg` is the preview composite only (the
  trimmed square on a black ground) — **do not plot it**.

## Reproduction

From the repo root after `pnpm install && pnpm build`, save the script
below as `center-diamond.mjs` anywhere and run
`node center-diamond.mjs concept-brainstorming/2026-12-02-0607`. It drives
core's `generateArctic` (Aztec diamond order 36, **seed 2**, preset
`weave`, wobble 0.35) and rules the borders and stitching around it;
output is byte-identical across runs. Preview:
`node scripts/svg-to-png.mjs concept-brainstorming/2026-12-02-0607/center-diamond-composite.svg concept-brainstorming/2026-12-02-0607/preview.png --width 1600`.

```js
// Center Diamond — an Amish Center Diamond quilt pieced by a uniformly random
// domino tiling of the Aztec diamond (core `generateArctic`, preset 'weave').
// Usage (from the repo root, after `pnpm install && pnpm build`):
//   node center-diamond.mjs <outDir>
import { mkdirSync, writeFileSync } from 'node:fs';
import { join, resolve } from 'node:path';
const { generateArctic, toSVG } = await import(resolve('packages/core/dist/index.js'));
const outDir = resolve(process.argv[2] ?? '.');
mkdirSync(outDir, { recursive: true });

const RES = 4;                        // px per mm
const PAGE_W = 297, PAGE_H = 420;     // A3 portrait — trimmed to a square after plotting
const SIDE = 290;                     // the finished square quilt, mm
const N = 36, SEED = 2;               // Aztec diamond order, tiling seed
const U = 2.7;                        // one lattice unit = the pitch of every rule (mm)
const OB = 10 * U, IB = 3 * U;        // outer / inner border widths
const M = (SIDE - 2 * N * U - 2 * OB - 2 * IB) / 2;  // clear edge of the square
const OX = (PAGE_W - SIDE) / 2, OY = 20;              // square's position on the A3 sheet
const px = (mm) => mm * RES;
const W = px(SIDE);
const C = px(2 * N * U), c0 = px(M + OB + IB), unit = px(U), half = unit / 2;

const lines = [];
const L = (layer, pts) => lines.push({ layer, points: pts });

// 1. the centre: the tiling, all four domino classes as welded spines
const r = generateArctic({ width: C, height: C, margin: 0, seed: SEED, order: N, preset: 'weave', upright: false, wobble: 0.35 });
for (const l of r.lines) L(l.layer, l.points.map((p) => ({ x: p.x + c0, y: p.y + c0 })));

// 2. borders, ruled at the same pitch as the spines
function clipDiag(cx, cy, w, k, sgn) {
  if (sgn === -1) { const u0 = Math.max(0, k - w), u1 = Math.min(w, k); return u1 - u0 < 1 ? null : [{ x: cx + u0, y: cy + k - u0 }, { x: cx + u1, y: cy + k - u1 }]; }
  const c = k - w, u0 = Math.max(0, c), u1 = Math.min(w, w + c);
  return u1 - u0 < 1 ? null : [{ x: cx + u0, y: cy + u0 - c }, { x: cx + u1, y: cy + u1 - c }];
}
function band(i0, i1, layer, cornerLayer) {
  const e0 = W - i1, w = i1 - i0;
  for (let t = i0 + half; t < i1; t += unit) {
    if (cornerLayer) {   // four side strips between square corner blocks
      L(layer, [{ x: i1, y: t }, { x: e0, y: t }]); L(layer, [{ x: i1, y: W - t }, { x: e0, y: W - t }]);
      L(layer, [{ x: t, y: i1 }, { x: t, y: e0 }]); L(layer, [{ x: W - t, y: i1 }, { x: W - t, y: e0 }]);
    } else {             // mitred band: each rule one closed ring
      L(layer, [{ x: t, y: t }, { x: W - t, y: t }, { x: W - t, y: W - t }, { x: t, y: W - t }, { x: t, y: t }]);
    }
  }
  if (cornerLayer) for (const [cx, cy, sgn] of [[i0, i0, 1], [e0, i0, -1], [i0, e0, -1], [e0, e0, 1]])
    for (let k = unit * Math.SQRT2 / 2; k < 2 * w; k += unit * Math.SQRT2) { const s = clipDiag(cx, cy, w, k, sgn); if (s) L(cornerLayer, s); }
}
band(px(M), px(M + OB), 'outer', 'corner');
band(px(M + OB), px(M + OB + IB), 'innerb', null);

// 3. quilting: dashed running stitch parallel to the diamond in the four dark triangles
const dash = px(2.2), gap = px(1.6), s = px(2 * U), inset = px(3);
function dashed(p, q) {
  const dx = q.x - p.x, dy = q.y - p.y, len = Math.hypot(dx, dy); if (len < dash) return;
  const ux = dx / len, uy = dy / len, cnt = Math.floor((len + gap) / (dash + gap)), pad = (len - (cnt * (dash + gap) - gap)) / 2;
  for (let i = 0; i < cnt; i++) { const t0 = pad + i * (dash + gap); L('thread', [{ x: p.x + ux * t0, y: p.y + uy * t0 }, { x: p.x + ux * (t0 + dash), y: p.y + uy * (t0 + dash) }]); }
}
const sh = (p, q) => { const dx = q.x - p.x, dy = q.y - p.y, l = Math.hypot(dx, dy); return [{ x: p.x + dx / l * inset, y: p.y + dy / l * inset }, { x: q.x - dx / l * inset, y: q.y - dy / l * inset }]; };
for (let t = C / 2 - s; t > s * 0.6; t -= s) {
  const c1 = c0 + C;
  dashed(...sh({ x: c0 + t, y: c0 }, { x: c0, y: c0 + t }));
  dashed(...sh({ x: c1 - t, y: c0 }, { x: c1, y: c0 + t }));
  dashed(...sh({ x: c0, y: c1 - t }, { x: c0 + t, y: c1 }));
  dashed(...sh({ x: c1, y: c1 - t }, { x: c1 - t, y: c1 }));
}

// 4. place the square on the A3 sheet and split into one SVG per ink
const placed = lines.map((l) => ({ ...l, points: l.points.map((p) => ({ x: p.x + px(OX), y: p.y + px(OY) })) }));
const INKS = {
  '1-cherry':  { hex: '#d03a4c', layers: ['domino-n', 'innerb'] },
  '2-blue':    { hex: '#4a6cc4', layers: ['domino-s', 'corner'] },
  '3-green':   { hex: '#2f9a74', layers: ['domino-e'] },
  '4-violet':  { hex: '#8a55b0', layers: ['domino-w', 'outer'] },
  '5-thread':  { hex: '#e9dfc6', layers: ['thread'] },
};
const dims = { physicalWidth: `${PAGE_W}mm`, physicalHeight: `${PAGE_H}mm` };
const page = (ls) => ({ lines: ls, width: px(PAGE_W), height: px(PAGE_H), seed: SEED });
const layerColors = {}, layerWidths = {};
for (const [name, ink] of Object.entries(INKS)) {
  const ls = placed.filter((l) => ink.layers.includes(l.layer)).map((l) => ({ ...l, layer: name }));
  layerColors[name] = ink.hex; layerWidths[name] = px(name === '5-thread' ? 0.35 : 0.7);
  writeFileSync(join(outDir, `center-diamond-ink-${name}.svg`), toSVG(page(ls), { strokeColor: ink.hex, strokeWidth: layerWidths[name], ...dims }));
  console.log(name, ls.length, 'strokes');
}
// composite preview of the trimmed 290 mm square (all inks, black card ground) — not a plot file
const all = Object.entries(INKS).flatMap(([name, ink]) => lines.filter((l) => ink.layers.includes(l.layer)).map((l) => ({ ...l, layer: name })));
writeFileSync(join(outDir, 'center-diamond-composite.svg'), toSVG({ lines: all, width: W, height: W, seed: SEED }, { layerColors, layerWidths, preserveLayerOrder: true, includeBackground: true, backgroundColor: '#151515', physicalWidth: SIDE + 'mm', physicalHeight: SIDE + 'mm' }));
```

## Wishes

- An `arctic` CLI command (the generator is core-only) with
  `--split-layers` per domino class, and a `--palette`/class→pen mapping
  so the four classes can share pens with other layers.
- A "pieced quilt" frame option in the stack compositor: ruled borders,
  mitred bands and corner blocks at a given pitch, so layouts like this
  don't need a scratch script.
- A dashed/running-stitch stroke mode (dash/gap in mm) as a general
  line treatment — useful for quilting, maps, and construction lines.
