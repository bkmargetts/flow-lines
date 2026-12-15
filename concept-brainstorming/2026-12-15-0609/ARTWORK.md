# Seven Doublings

*Two inks on cream etching paper, A3 landscape, 2026.*

![preview](preview.png)

## Statement

Seven Aztec diamonds — orders 2, 4, 8, 16, 32, 64, 128 — each tiled with
dominoes chosen **exactly uniformly at random**, laid along one horizon.
Every domino on the sheet is the same physical size (0.68 mm per lattice
step), so the only thing that changes from left to right is *how many* of
them there are. Only two of the four domino classes are inked: the
north-facing ones in Prussian blue, the south-facing ones in burnt
sienna.

At the left nothing is happening — a speck, a smudge, a few dashes with no
plan. Somewhere around 16 the dashes start to stack into ruled caps; by 64
there is an ice cap above and a fired-earth cap below with a churning
temperate band between; at 128 the boundary has hardened into a circle.
Nobody drew that circle. It's the *arctic circle theorem*
(Jockusch–Propp–Shor): a random tiling of a large enough diamond freezes
solid outside the inscribed circle and stays liquid inside it, and the
edge between the two gets sharper the more pieces you have. The rule
stays the same all the way along; what you're watching is order turning
up once there's enough scale for it to show.

It survived the cull over every single-diamond render (one huge blue drop,
a four-ink compass, a 3×2 grid of states) because the circle only becomes
legible as an *event* when you can see it absent first. Read left to
right it's a growth sequence — seed, bud, fruit, planet — and the scale
labels underneath give it the flat honesty of a specimen plate. I'd pin
it up: the big diamond holds a wall on its own, and the small ones
reward walking up close.

## Materials

| Item | Spec |
|---|---|
| Paper | Hahnemühle Museum Etching 350 gsm, natural white (cream, ≈ `#f3ede0`), cut to A3 (420 × 297 mm), landscape. Any heavy hot-pressed cotton rag in a warm white will do; avoid cold-press, which breaks the 0.68 mm rules. |
| Pen A | 0.30 mm technical pen (Rotring Isograph 0.30 or similar refillable) filled with **Prussian blue** — Diamine *Prussian Blue*, target `#1f3352` |
| Pen B | Second 0.30 mm technical pen filled with **burnt sienna** — Diamine *Ancient Copper* or any iron-oxide red-brown, target `#9a4a2a` |
| Pen C | 0.1–0.2 mm fineliner in **warm grey** — Copic Multiliner SP *Warm Gray*, target `#6b6862` |
| Other | Low-tack drafting tape; a 2H pencil for signing |

Use separate pens rather than cleaning one between colours: the two
inks share the same 0.68 mm lattice and you want identical line weight.

## Process

1. Tape the sheet to the plotter bed at all four corners with low-tack
   tape and leave it taped until the end. Registration matters: the two
   inks interleave dash by dash inside every circle, so the sheet must
   not move between passes.
2. Plot **`artwork-layer-1-prussian.svg`** with Pen A (Prussian blue,
   0.30 mm). These are the north-class dominoes: the upper caps of every
   diamond plus about half the dashes inside each circle.
3. Leave to dry for **20 minutes** (iron-gall-free dye inks on cotton
   rag; longer if humid). The sienna dashes cross close to wet blue ends
   in the liquid region.
4. Plot **`artwork-layer-2-sienna.svg`** with Pen B (burnt sienna,
   0.30 mm): the lower caps and the other half of each circle's dashes.
5. Plot **`artwork-layer-3-graphite.svg`** with Pen C (warm grey,
   0.1–0.2 mm): the order labels `2 4 8 16 32 64 128`, one centred under
   each diamond on a common baseline.
6. Untape, let it rest flat overnight. Sign and title in 2H pencil at
   the bottom right, under the `128` label's baseline: *Seven Doublings,
   2026*.
7. Present float-mounted in a white box frame with ≥ 60 mm of mount on
   every side. Don't crop: the empty paper to the left of the `2` speck
   is part of the piece.

## Plot settings

- Sheet: A3 landscape, 420 × 297 mm; the SVGs carry physical `420mm` /
  `297mm` dimensions (viewBox 1680 × 1188, 4 px/mm)
- Composition: seven diamonds centred on a horizon at 47 % of sheet
  height; widths 2.7 → 174 mm, 6 mm gaps, ≈ 18 mm side margins; the
  largest is 173 mm tall
- Lattice step: 0.68 mm on every diamond (so rule spacing in the frozen
  caps is 0.68 mm: mid-tone with a 0.30 mm nib, not solid)
- Pen widths: 0.30 mm (layers 1 and 2), 0.1–0.2 mm (layer 3)
- Strokes: 5,181 in total, plot-ordered with `orderPlot` (reordered,
  never chained, so each domino keeps its crisp square ends)
- Pen-down travel: ≈ 7.7 m Prussian, ≈ 7.7 m sienna, 0.08 m captions.
  The two inked classes have the same pen-down length because every
  Aztec-diamond tiling has exactly as many north as south dominoes.

## Reproduction

Deterministic from one integer seed (`7`; each diamond uses
`7 * 1000 + n`). There's no CLI command for `arctic` yet, so this calls
the core package directly. Build the repo, save the script as
`doubling.mjs` **in the repo root**, then run:

```sh
pnpm install && pnpm build
node doubling.mjs concept-brainstorming/2026-12-15-0609 7
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-15-0609/artwork.svg \
  concept-brainstorming/2026-12-15-0609/preview.png --width 2400 --background '#f3ede0'
```

This writes `artwork.svg` (all three inks, for preview) and the three
per-pen `artwork-layer-*.svg` files, byte-identical to the committed ones
(checked by running it twice and comparing).

```js
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';
const root = process.cwd();
const outDir = process.argv[2] ?? '.';
const SEED = Number(process.argv[3] ?? 7);
mkdirSync(outDir, { recursive: true });
const { generateArctic, toSVG, toSVGLayers, orderPlot } = await import(join(root, 'packages/core/dist/index.js'));
const { textToStrokes, textWidth } = await import(join(root, 'packages/core/dist/stroke-font.js'));

const PX = 4;                       // px per mm
const W = 420 * PX, H = 297 * PX;   // A3 landscape
const U = 0.68 * PX;                // one lattice unit — identical in every diamond
const GAP = 6 * PX;
const ORDERS = [2, 4, 8, 16, 32, 64, 128];
const INK = { 'domino-n': '#1f3352', 'domino-s': '#9a4a2a', 'caption': '#6b6862' };

const total = ORDERS.reduce((s, n) => s + 2 * n * U, 0) + GAP * (ORDERS.length - 1);
const cy = H * 0.47;
const maxH = (2 * ORDERS.at(-1) - 1) * U;
const capY = cy + maxH / 2 + 9 * PX;
const CAP = 2.6 * PX;

let x = (W - total) / 2;
const lines = [];
for (const n of ORDERS) {
  const w = 2 * n * U, h = (2 * n - 1) * U;
  const r = generateArctic({ width: w, height: h, seed: SEED * 1000 + n, order: n, marks: 'horizontals', wobble: 0.35 });
  for (const l of r.lines) lines.push({ ...l, points: l.points.map((p) => ({ x: p.x + x, y: p.y + cy - h / 2 })) });
  const label = String(n);
  for (const s of textToStrokes(label, x + w / 2 - textWidth(label, CAP) / 2, capY, CAP)) lines.push({ points: s, layer: 'caption' });
  x += w + GAP;
}

const result = orderPlot({ lines, width: W, height: H, seed: SEED });
const common = { strokeWidth: 0.3 * PX, physicalWidth: '420mm', physicalHeight: '297mm' };
writeFileSync(join(outDir, 'artwork.svg'), toSVG(result, { ...common, layerColors: INK }));
const names = { 'domino-n': 'artwork-layer-1-prussian', 'domino-s': 'artwork-layer-2-sienna', 'caption': 'artwork-layer-3-graphite' };
for (const { layer, svg } of toSVGLayers(result, { ...common, layerColors: INK })) writeFileSync(join(outDir, `${names[layer]}.svg`), svg);
const len = {};
for (const l of result.lines) { let d = 0; for (let i = 1; i < l.points.length; i++) d += Math.hypot(l.points[i].x - l.points[i-1].x, l.points[i].y - l.points[i-1].y); len[l.layer] = (len[l.layer] ?? 0) + d / PX / 1000; }
console.log(result.lines.length, 'strokes; pen-down m', len);
```

## Wishes

- **An `arctic` CLI command** with a `--fit lattice` mode (a fixed mm per
  lattice step instead of fit-to-box), so constant-scale sequences like
  this don't need a script.
- **Fit to the diamond, not to the inked marks.** `generateArctic`
  centres and scales the bounding box of whatever classes are inked, so
  with `marks: 'one'` a small diamond floats off-centre and changes size.
  The script works around it by sizing each box to the known
  `(2n − 1)`-unit spine extent of the `horizontals` marks.
- **Order 256 across two sheets.** The next doubling would be a 348 mm
  diamond at this lattice step: an eighth panel on its own A3 sheet,
  hung to the right, would be the honest end of the sequence.
