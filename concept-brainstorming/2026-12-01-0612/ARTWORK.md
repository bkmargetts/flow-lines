# Center Diamond, 1,640 Pieces

*A quilt nobody designed. 297 × 297 mm, four opaque inks and a silver running stitch on black card.*

## Statement

The Amish *Center Diamond* is one of the great abstract compositions of the
last two centuries: a wide plain border with contrasting corner blocks, a
thin inner border, a black field, and a big diamond set on point. In a real
quilt the diamond is cut from a single fabric. Here it is pieced from 1,640
dominoes, and the piecing was not designed. It is a **uniformly random
domino tiling of the Aztec diamond of order 40**, sampled exactly by domino
shuffling (the repo's new `arctic` generator, which no earlier session had
used).

Each domino belongs to one of four classes (north, south, east, west), and
each class gets its own ink. The *arctic circle theorem* (Jockusch–Propp–Shor)
says that a random tiling like this one freezes into perfect brick courses
in its four corners and stays disordered inside the circle inscribed in the
diamond. Nobody drew a circle, and nobody put the colours in order. The
solid red, green, violet and blue wedges at the four points are where the
tiling froze, and the scrappy patchwork in the middle is where it didn't. In
seed 11 the edge between the two is easy to see: the green corner pushes in
along a clean arc, and red pieces drift up into the top wedge.

Why this one survived the cull: the bare generator output (thin spines, high
order) is a diagram, and with four inks at order 200 the centre turned to
mud. It came to life once each domino was filled as a solid hatched patch
with a reserved-paper seam, at an order low enough to read every piece.
At that point it stopped looking like mathematics and started looking like
textile. The quilt frame does the rest. It gives a 19th-century folk form to
a 1990s combinatorics result, and the running-stitch layer (cable twist in
the border, echo quilting in the black field) puts a human hand back on top
of a machine-sampled field. To me it holds up as a gallery object: from
across a room you see a quilt, and up close you count pieces and find the
circle.

## Materials

| Item | Spec |
|---|---|
| Paper | Black card, smooth, 270–300 gsm (e.g. Daler-Rowney black mount card or Canson Mi-Teintes Black #425, smooth side), cut to **297 × 297 mm** from A3 |
| Ink 1, green | Uni Posca PC-1MR (0.7 mm) **Green**, approx. `#1f8f66` |
| Ink 2, blue | Uni Posca PC-1MR (0.7 mm) **Blue**, approx. `#2f55b5` |
| Ink 3, red | Uni Posca PC-1MR (0.7 mm) **Red**, approx. `#d8343a` |
| Ink 4, violet | Uni Posca PC-1MR (0.7 mm) **Violet**, approx. `#7d44a6` |
| Stitch | Sakura Gelly Roll Metallic **Silver** (0.4 mm line, size 08), approx. `#cfcfcf` |
| Other | Low-tack masking tape; a scrap of the same card for priming pens; float frame with 10 mm spacers |

Posca is a water-based acrylic paint marker. It is opaque on black and dries
flat and matte, which is the look of a cotton solid. The silver gel sits on
top with a slight sheen, like thread.

## Process

1. Trim the black card to 297 × 297 mm and tape it square to the plotter bed
   at the origin. **Don't move it until all five passes are done.** Every
   layer SVG shares the same 297 × 297 mm canvas, so registration is just
   leaving the sheet where it is.
2. Shake and prime each Posca on scrap until it flows evenly. A starved
   marker leaves striped patches.
3. **Pass 1:** `artwork-layer-green.svg`, Posca Green. (East frozen wedge, green
   pieces, inner border.)
4. **Pass 2:** `artwork-layer-blue.svg`, Posca Blue. (South wedge, blue pieces.)
5. **Pass 3:** `artwork-layer-red.svg`, Posca Red. (North wedge, red pieces,
   four corner blocks.)
6. **Pass 4:** `artwork-layer-violet.svg`, Posca Violet. (West wedge, violet
   pieces, the wide outer border. This is the longest pass.)
   The four colour layers never overlap (every patch is separated by a
   0.8 mm seam of bare card), so passes 1–4 can follow each other with only
   a 5-minute pause to keep the pen carriage from smudging fresh paint.
7. Let the sheet dry **at least 2 hours** (overnight is better). The silver
   gel must not drag wet acrylic.
8. **Pass 5:** `artwork-layer-stitch.svg`, Gelly Roll Silver, slow speed
   (≈ 60 % of normal) so the gel lays down a full line over the matte
   Posca. This pass draws the cable twist across the violet border, a
   stitched square in each red corner block, and diagonal echo quilting in
   the four black corner triangles.
9. Dry 30 minutes. Float-mount in a deep black or natural oak frame on
   10 mm spacers, so the edges of the card cast a shadow the way a quilt
   hangs off a wall.

## Plot settings

- Sheet: 297 × 297 mm custom (trimmed A3), single sheet, no tiling.
- Outer paper margin 12 mm; border 20 mm; corner blocks 20 × 20 mm; inner
  border 5 mm; seams 1.6 mm (borders) and 0.8 mm (pieces).
- Tiling: Aztec diamond order 40, 1,640 dominoes, lattice unit 2.72 mm.
- Fill pens 0.7 mm at 0.55 mm hatch pitch; stitch pen 0.4 mm, dashes ≈ 2.4 mm
  on 1.6 mm gaps.
- Pen travel (pen down): green 14.1 m · blue 5.6 m · red 8.1 m ·
  violet 38.3 m · stitch 4.2 m. Strokes are reordered (`orderPlot`) to
  minimise pen-up travel but never chained, so every patch keeps square ends.
- `artwork.svg` is the full-colour composite, for reference and preview only.
  Plot the five `artwork-layer-*.svg` files.

## Reproduction

There is no CLI command for `arctic` yet, so the piece comes from a scratch
script driving the built core package. From the repo root, after
`pnpm install && pnpm build`, save the script below as `centre.mjs` (anywhere)
and run:

```sh
node centre.mjs concept-brainstorming/2026-12-01-0612 \
  '{"name":"artwork","split":"artwork-layer","seed":11,"stitchPitch":7}'
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-01-0612/artwork.svg \
  concept-brainstorming/2026-12-01-0612/preview.png --width 1600 --background '#161515'
```

This writes all six SVGs, byte-for-byte (checked by running it twice and
comparing). Seed 11 is the tiling. Every other random choice in the script
(the stitch phases and dash lengths) comes from a small LCG seeded from the
same number.

```js
// Center Diamond — an Amish-style quilt whose piecing is a uniformly random
// domino tiling of the Aztec diamond (core generateArctic). Each domino spine
// is filled as a solid hatched bar with a reserved seam; borders and corner
// blocks are hatched rectangles; a running-stitch layer echo-quilts the black
// corner triangles. Usage: node centre.mjs <outDir> '<json opts>'
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';
const { generateArctic, toSVG, orderPlot, BASE_PX_PER_MM: PX } = await import(join(process.cwd(), 'packages/core/dist/index.js'));
const out = process.argv[2]; mkdirSync(out, { recursive: true });
const o = { side: 297, order: 40, seed: 11, pen: 0.7, pitch: 0.55, seam: 0.8,
  pageMargin: 12, border: 20, gap: 1.6, inner: 5, stitchPen: 0.4, stitchPitch: 5, dash: 2.4, dashGap: 1.6,
  ink: { n: 'red', s: 'blue', e: 'green', w: 'violet' }, borderInk: 'violet', blockInk: 'red', innerInk: 'green',
  ...JSON.parse(process.argv[3] ?? '{}') };
const mm = (v) => v * PX;
const SIDE = mm(o.side), pen = mm(o.pen), pitch = mm(o.pitch), seam = mm(o.seam);
const lines = [];
const layerOf = (ink) => `ink-${ink}`;

// Parallel hatch lines filling a band around segment A→B with half-width `half`.
function band(A, B, half, layer, endInset = 0) {
  const dx = B.x - A.x, dy = B.y - A.y, L = Math.hypot(dx, dy), ux = dx / L, uy = dy / L, nx = -uy, ny = ux;
  const a = { x: A.x + ux * endInset, y: A.y + uy * endInset }, b = { x: B.x - ux * endInset, y: B.y - uy * endInset };
  const span = 2 * half - pen;
  const k = Math.max(1, Math.round(span / pitch) + 1);
  for (let i = 0; i < k; i++) {
    const t = k === 1 ? 0 : -span / 2 + (i * span) / (k - 1);
    const p = [{ x: a.x + nx * t, y: a.y + ny * t }, { x: b.x + nx * t, y: b.y + ny * t }];
    lines.push({ points: i % 2 ? p.reverse() : p, layer });
  }
}
// Rectangle [x0,x1]×[y0,y1] hatched along its long axis (or `dir`).
function rect(x0, y0, x1, y1, layer, dir) {
  const horiz = dir ? dir === 'h' : x1 - x0 >= y1 - y0;
  if (horiz) band({ x: x0, y: (y0 + y1) / 2 }, { x: x1, y: (y0 + y1) / 2 }, (y1 - y0) / 2, layer, pen / 2);
  else band({ x: (x0 + x1) / 2, y: y0 }, { x: (x0 + x1) / 2, y: y1 }, (x1 - x0) / 2, layer, pen / 2);
}

// ---- borders: wide outer border with corner blocks, then a thin inner border
const m0 = mm(o.pageMargin), b = mm(o.border), g = mm(o.gap), ib = mm(o.inner);
const m1 = m0 + b, E = SIDE;
const B = layerOf(o.borderInk), K = layerOf(o.blockInk), I = layerOf(o.innerInk);
rect(m0 + b + g / 2, m0, E - m1 - g / 2, m1 - g / 2, B, 'h');             // top
rect(m0 + b + g / 2, E - m1 + g / 2, E - m1 - g / 2, E - m0, B, 'h');     // bottom
rect(m0, m1 + g / 2, m1 - g / 2, E - m1 - g / 2, B, 'v');                 // left
rect(E - m1 + g / 2, m1 + g / 2, E - m0, E - m1 - g / 2, B, 'v');         // right
for (const [x, y] of [[m0, m0], [E - m1, m0], [m0, E - m1], [E - m1, E - m1]])
  rect(x + (x === m0 ? 0 : g / 2), y + (y === m0 ? 0 : g / 2), x + b - (x === m0 ? g / 2 : 0), y + b - (y === m0 ? g / 2 : 0), K, 'h');
const f0 = m1 + g / 2, f1 = E - m1 - g / 2;                                // inner border box
const i0 = f0, i1 = f1;
rect(i0, i0, i1, i0 + ib, I, 'h'); rect(i0, i1 - ib, i1, i1, I, 'h');
rect(i0, i0 + ib + g, i0 + ib, i1 - ib - g, I, 'v'); rect(i1 - ib, i0 + ib + g, i1, i1 - ib - g, I, 'v');
const F0 = i0 + ib + g, F1 = i1 - ib - g;                                  // field square

// ---- centre diamond: the domino tiling, inscribed in the field
const fieldW = F1 - F0;
const r = generateArctic({ width: fieldW, height: fieldW, margin: mm(o.diamondInset ?? 1.8), seed: o.seed, order: o.order, marks: 'all', upright: false, wobble: 0, optimize: false });
const lens = r.lines.map((l) => Math.hypot(l.points.at(-1).x - l.points[0].x, l.points.at(-1).y - l.points[0].y)).sort((a, b) => a - b);
const unit = lens[0] / 2;
const cls = { 'domino-n': 'n', 'domino-s': 's', 'domino-e': 'e', 'domino-w': 'w' };
for (const l of r.lines) {
  const a = l.points[0], c = l.points.at(-1);
  band({ x: a.x + F0, y: a.y + F0 }, { x: c.x + F0, y: c.y + F0 }, unit / 2 - seam / 2, layerOf(o.ink[cls[l.layer]]), seam / 2 + pen / 2);
}

// ---- hand quilting: running stitch echoing the diamond in the corner triangles
// Diamond vertices (spine extents shrink the diamond slightly; use the field box).
let rng = (o.seed * 2654435761) >>> 0;
const rand = () => ((rng = (Math.imul(rng, 1664525) + 1013904223) >>> 0) / 4294967296);
const cx = (F0 + F1) / 2, R = fieldW / 2;
const st = layerOf('stitch');
const inset = mm(2.5);
for (const [sx, sy] of [[-1, -1], [1, -1], [-1, 1], [1, 1]]) {
  // lines parallel to the diamond edge |x|+|y| = R inside the corner: |x|+|y| = R + d
  for (let d = mm(o.stitchPitch) * 0.6; ; d += mm(o.stitchPitch)) {
    // segment between the two field edges: points where x=sx*R' / y=sy*R'
    const s = R + d;
    if (s > 2 * R - inset * 1.5) break;
    const p = { x: sx * (R - inset), y: sy * (s - (R - inset)) }, q = { x: sx * (s - (R - inset)), y: sy * (R - inset) };
    const L = Math.hypot(q.x - p.x, q.y - p.y);
    if (L < mm(4)) continue;
    const ph = rand() * 10, amp = mm(0.35), wl = mm(40 + rand() * 30);
    const ux = (q.x - p.x) / L, uy = (q.y - p.y) / L;
    const at = (t) => { const w = amp * Math.sin(ph + (t / wl) * 2 * Math.PI) + amp * 0.5 * Math.sin(ph * 1.7 + (t / wl) * 5.3); return { x: cx + p.x + ux * t - uy * w, y: cx + p.y + uy * t + ux * w }; };
    let t = rand() * mm(o.dashGap);
    while (t < L) {
      const len = mm(o.dash) * (0.85 + 0.3 * rand()); const t1 = Math.min(L, t + len);
      if (t1 - t > mm(0.8)) lines.push({ points: [at(t), at((t + t1) / 2), at(t1)], layer: st });
      t = t1 + mm(o.dashGap) * (0.8 + 0.4 * rand());
    }
  }
}

// Running stitch along an arbitrary polyline fn at(t), t∈[0,L].
function stitchAlong(at, L) {
  let t = rand() * mm(o.dashGap);
  while (t < L) {
    const len = mm(o.dash) * (0.85 + 0.3 * rand()); const t1 = Math.min(L, t + len);
    if (t1 - t > mm(0.8)) lines.push({ points: [at(t), at((t * 2 + t1) / 3), at((t + 2 * t1) / 3), at(t1)], layer: st });
    t = t1 + mm(o.dashGap) * (0.8 + 0.4 * rand());
  }
}
if (o.cable !== false) {
  // Twisted cable in each border strip: two sinusoids in antiphase about the strip's centre line.
  const half = b / 2, A = (half - g / 2) * 0.62;
  const strips = [
    [{ x: m1 + g, y: m0 + half - g / 4 }, { x: E - m1 - g, y: m0 + half - g / 4 }],
    [{ x: m1 + g, y: E - m0 - half + g / 4 }, { x: E - m1 - g, y: E - m0 - half + g / 4 }],
    [{ x: m0 + half - g / 4, y: m1 + g }, { x: m0 + half - g / 4, y: E - m1 - g }],
    [{ x: E - m0 - half + g / 4, y: m1 + g }, { x: E - m0 - half + g / 4, y: E - m1 - g }],
  ];
  for (const [P, Q] of strips) {
    const L = Math.hypot(Q.x - P.x, Q.y - P.y), ux = (Q.x - P.x) / L, uy = (Q.y - P.y) / L;
    const waves = Math.round(L / mm(o.cableWave ?? 26));
    for (const ph of [0, Math.PI]) {
      // fine sampling so the dashes follow the curve
      const at = (t) => { const w = A * Math.sin(ph + (t / L) * waves * 2 * Math.PI); return { x: P.x + ux * t - uy * w, y: P.y + uy * t + ux * w }; };
      // stitch along arc length approx (sin amplitude modest) — sample by t
      stitchAlong(at, L);
    }
  }
  // corner blocks: a stitched square, inset
  for (const [x, y] of [[m0, m0], [E - m1, m0], [m0, E - m1], [E - m1, E - m1]]) {
    const ins = b * 0.28, x0 = x + ins, y0 = y + ins, x1 = x + b - ins, y1 = y + b - ins;
    const pts = [{ x: x0, y: y0 }, { x: x1, y: y0 }, { x: x1, y: y1 }, { x: x0, y: y1 }, { x: x0, y: y0 }];
    for (let i = 0; i < 4; i++) { const a = pts[i], c = pts[i + 1], L = Math.hypot(c.x - a.x, c.y - a.y); stitchAlong((t) => ({ x: a.x + (c.x - a.x) * t / L, y: a.y + (c.y - a.y) * t / L }), L); }
  }
}

const PLOT_ORDER = ['ink-green', 'ink-blue', 'ink-red', 'ink-violet', 'ink-stitch'];
const plotted = orderPlot({ lines, width: SIDE, height: SIDE, seed: o.seed });
const res = { ...plotted, lines: [...plotted.lines].sort((a, b) => PLOT_ORDER.indexOf(a.layer) - PLOT_ORDER.indexOf(b.layer)) };
const pal = { 'ink-red': '#d8343a', 'ink-blue': '#2f55b5', 'ink-green': '#1f8f66', 'ink-violet': '#7d44a6', 'ink-stitch': '#cfcfcf', ...(o.pal ?? {}) };
const widths = Object.fromEntries(Object.keys(pal).map((k) => [k, k === 'ink-stitch' ? mm(o.stitchPen) : pen]));
writeFileSync(join(out, `${o.name ?? 'preview'}.svg`), toSVG(res, { layerColors: pal, layerWidths: widths, strokeWidth: pen, preserveLayerOrder: true, physicalWidth: o.side, physicalHeight: o.side }));
if (o.split) for (const layer of new Set(res.lines.map((l) => l.layer))) {
  const sub = { ...res, lines: res.lines.filter((l) => l.layer === layer) };
  writeFileSync(join(out, `${o.split}-${layer.replace('ink-', '')}.svg`), toSVG(sub, { strokeWidth: layer === 'ink-stitch' ? mm(o.stitchPen) : pen, physicalWidth: o.side, physicalHeight: o.side }));
}
const by = {}; for (const l of res.lines) { by[l.layer] ??= 0; for (let i = 1; i < l.points.length; i++) by[l.layer] += Math.hypot(l.points[i].x - l.points[i - 1].x, l.points[i].y - l.points[i - 1].y); }
console.log(o.name, 'unit', (unit / PX).toFixed(2), 'mm; dominoes', o.order * (o.order + 1), Object.fromEntries(Object.entries(by).map(([k, v]) => [k, (v / PX / 1000).toFixed(1) + ' m'])));
```

## Wishes

- **An `arctic` CLI command** (and an `arctic` stack layer) so this can be
  reproduced without a scratch script.
- **A "patch" mark for `arctic`**: each domino filled as a solid hatched bar
  with a seam inset, instead of a single spine. It's the move that turned
  this from diagram into textile, and the script above shows how little it
  takes.
- **A running-stitch line primitive in core**: dash/gap pattern along any
  polyline with hand jitter. It would be useful far beyond quilts: sewn
  borders, map tracks, cut lines.
- A **quilt-block layout helper** (border / corner block / field nesting with
  seams) could become a whole family: Sunshine & Shadow, Bars, and Nine
  Patch, each filled by a different generator.
