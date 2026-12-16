# Condensation

*Four sheets, A4 portrait, blue-black ink on hot-press cotton rag. Orders 6 · 18 · 54 · 162.*

## Statement

Each sheet is one uniformly random way to tile a diamond with dominoes. Only
one of the four domino classes is inked: the horizontal dominoes that drift
"north". The diamond is the same physical size on all four sheets. The only
thing that changes is *n*, the number of dominoes along each side, which
triples from one sheet to the next.

At order 6 there are seven dashes and nothing to see. By order 18 the marks
crowd towards the top. At 54 a cap of welded rules forms. At 162 the
cap has frozen solid, and below it the marks melt into a liquid of short dashes
held inside an exact circular arc. Together they make a drop, point up and
round at the base, hanging on the paper. Nobody drew that shape. The arctic
circle theorem (Jockusch–Propp–Shor, 1998) says that as *n* grows, a random
tiling freezes into brick-regular corners and stays disordered inside the
inscribed circle, and that the boundary gets sharper the larger *n* is. Nothing
in the sampling algorithm mentions a circle.

I kept this piece because the series shows something a single sheet can't:
**a form coming out of chance**. The first sheet is almost empty paper. The
last one looks like an etching, with a cap of ruled lines like ice, a ragged
melt line and a falling spray. Hung in a row, they read like a time-lapse of
a bead of water gathering on glass, and that is also what the mathematics is
doing. This was the first session to use the new Arctic generator. Earlier
candidates I dropped were the four-ink `weave` (a pastel muddle: four classes in
four colours flatten into an even grey), the two-ink `horizon` (a lens, but
static), the full outline `brick` (honest but inert), and a single big A3 drop.
The single sheet was beautiful, but on its own it was a diagram. In the series
it becomes an event.

## Materials

- **Paper:** 4 sheets of 100% cotton hot-press watercolour paper, 300 gsm,
  bright white (e.g. Arches Aquarelle Hot Press Bright White, or Hahnemühle
  Platinum Rag 300), cut to **A4 (210 × 297 mm)**. If you can, tear rather than
  cut the two long edges for a soft deckle. Hot-press is essential: at order
  162 the rules are 0.52 mm apart, and cold-press tooth breaks them up.
- **Pen:** Sakura Pigma Micron **01** (0.25 mm), colour **Blue-Black**
  (≈ `#1d2b4a`). Use one pen for sheets 1–3 and a **fresh** pen for sheet 4,
  which draws about 3,100 strokes and would otherwise visibly lighten towards
  the end.
- **Mounting:** 4 identical float mounts or frames, each 30 × 40 cm with a
  white or natural-ash moulding. Use archival hinging tissue and wheat-starch
  paste.
- A soft graphite pencil (2B) for signing.

## Process

1. Condition the paper overnight in the studio's humidity so it lies flat.
   Tape each sheet to the plotter bed at all four corners with low-tack
   artist's tape, square to the plotter's x-axis. The horizontal rules expose
   any skew immediately.
2. Set the plotter to A4 portrait with the SVG's physical size (210 × 297 mm,
   **no scaling, no margin offset**). Every sheet must place the drop in the
   same position, so the four can hang as a registered row.
3. Plot `condensation-1-order-6.svg`, then `-2-order-18.svg`, then
   `-3-order-54.svg`, each on its own sheet, with the first Micron 01
   Blue-Black. Pen-down speed should be moderate (≈ 25 mm/s).
4. Change to a fresh Micron 01 Blue-Black. Plot
   `condensation-4-order-162.svg` at a **slower** pen-down speed (≈ 15 mm/s)
   so the fineliner keeps a consistent line through the dense frozen cap.
   Watch the first minute: if the paper starts to cockle under the dense cap,
   pause and let it settle. Expect about 35–50 min on a typical AxiDraw-class
   plotter.
5. Let everything dry for 30 min. Pigma is archival and waterproof once dry.
6. Under each caption, on the bottom margin's right side, sign and number in
   2B pencil (`n/10`). The plotted `ORDER n` captions are the only text on the
   face.
7. Float-mount each sheet centred in its frame. Hang the four in a single
   horizontal row, in order 6 → 162 from left to right, with **6 cm** gaps
   and centres on one line, so the drops sit level and the eye reads them as
   one object condensing.

## Plot settings

| Sheet | File | Order *n* | Seed | Strokes | Pen-up travel |
|---|---|---|---|---|---|
| 1 | `condensation-1-order-6.svg` | 6 | 4 | 17 | ≈ 0.35 m |
| 2 | `condensation-2-order-18.svg` | 18 | 7 | 61 | ≈ 0.66 m |
| 3 | `condensation-3-order-54.svg` | 54 | 3 | 377 | ≈ 1.7 m |
| 4 | `condensation-4-order-162.svg` | 162 | 3 | 3,094 | ≈ 4.5 m |

- Paper A4 portrait (210 × 297 mm). The full diamond is 170 mm wide on every
  sheet (only the drop is inked: 120 mm wide, 145 mm tall), centred just above
  the middle of the sheet. The caption has a 2.6 mm cap height and sits 18 mm
  below the drop.
- One pen: 0.25 mm, single layer per sheet.
- Hand wobble: amplitude 0.3 px (0.1 mm), wavelength 90 px, per-sheet seed.
  It is just enough that the rules read as drawn, not ruled.
- Strokes are reordered with `orderPlot` and never chained, so dashes stay
  discrete with crisp ends.

## Reproduction

Run from the repo root after `pnpm install && pnpm build`. The script writes
all four SVGs into the given folder. It is byte-for-byte deterministic: two
runs were compared with `cmp` and matched.

```sh
node condense.mjs concept-brainstorming/2026-12-16-0610
# seeds default to 4 7 3 3; to override: node condense.mjs <outDir> 4 7 3 3
```

The preview recolours the ink to Blue-Black on warm white and lays the four
sheets out as they'd hang:

```sh
for f in concept-brainstorming/2026-12-16-0610/*.svg; do
  node scripts/svg-to-png.mjs "$f" "pv/$(basename "${f%.svg}").png" --width 800 \
    --background '#fbfaf6' --stroke '#1d2b4a'
done
# then paste the four PNGs into one row on a #d9d6cf ground with 12%-of-width gutters
```

`condense.mjs`:

```js
// condense.mjs — "Condensation": four uniformly random domino tilings of the
// Aztec diamond at orders 6, 18, 54, 162, inking only the north-going class.
// Every sheet places the FULL diamond at the same physical size, so the drop
// is the same object on every sheet; only n changes. Run from the repo root
// after `pnpm build`:  node condense.mjs <outDir> [seed6 seed18 seed54 seed162]
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const core = await import(join(process.cwd(), 'packages', 'core', 'dist', 'index.js'));
const { textToStrokes, textWidth } = await import(join(process.cwd(), 'packages', 'core', 'dist', 'stroke-font.js'));
const { shuffleAztec, dominoClass, applyHandDrawnStyle, orderPlot, toSVG, getPaperSize, pageMetrics, BASE_PX_PER_MM, measurePenTravel } = core;

const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });
const ORDERS = [6, 18, 54, 162];
const SEEDS = process.argv.slice(3, 7).map(Number);
const DEFAULT_SEEDS = [4, 7, 3, 3];

const m = pageMetrics(getPaperSize('a4'), 'portrait', BASE_PX_PER_MM); // 210 x 297 mm
const W = m.widthPx, H = m.heightPx, mm = m.pxPerMm;
const DIAMOND_MM = 170;      // full diamond width on every sheet
const PEN_MM = 0.25;         // Micron 01

// Spine of a north-class (horizontal) domino: full length, so frozen
// neighbours share endpoints and weld into rules.
function spines(dominoes, n) {
  const segs = [];
  for (const d of dominoes) {
    if (dominoClass(d, n) !== 'N') continue;
    segs.push({ y: d.y + 0.5, x0: d.x, x1: d.x + 2 });
  }
  // weld collinear touching segments row by row
  const rows = new Map();
  for (const s of segs) { if (!rows.has(s.y)) rows.set(s.y, []); rows.get(s.y).push(s); }
  const runs = [];
  for (const [y, list] of [...rows].sort((a, b) => b[0] - a[0])) {
    list.sort((a, b) => a.x0 - b.x0);
    let cur = null;
    for (const s of list) {
      if (cur && Math.abs(cur.x1 - s.x0) < 1e-9) cur.x1 = s.x1;
      else { if (cur) runs.push(cur); cur = { y, x0: s.x0, x1: s.x1 }; }
    }
    if (cur) runs.push(cur);
  }
  return runs;
}

const summary = [];
ORDERS.forEach((n, i) => {
  const seed = SEEDS[i] || DEFAULT_SEEDS[i];
  const dominoes = shuffleAztec(n, seed);
  const k = (DIAMOND_MM * mm) / (2 * n); // px per lattice unit
  // the drop spans lattice y from +n (apex) down to -n/sqrt2 (circle bottom);
  // centre that span a touch above the sheet's middle
  const dropMid = (n + -n / Math.SQRT2) / 2;
  const cy = H * 0.465;
  const place = (x, y) => ({ x: W / 2 + x * k, y: cy - (y - dropMid) * k });
  const lines = spines(dominoes, n).map((r) => ({ points: [place(r.x0, r.y), place(r.x1, r.y)], layer: 'drop' }));

  // densify so the wobble can bend long rules
  for (const l of lines) {
    const [a, b] = l.points; const steps = Math.max(1, Math.ceil(Math.hypot(b.x - a.x, b.y - a.y) / (2 * mm)));
    l.points = Array.from({ length: steps + 1 }, (_, j) => ({ x: a.x + (b.x - a.x) * j / steps, y: a.y + (b.y - a.y) * j / steps }));
  }
  let res = applyHandDrawnStyle({ lines, width: W, height: H, seed }, { amplitude: 0.3, wavelength: 90, jitter: 0.09, seed });

  // caption: ORDER n, small, centred under the drop
  const cap = 2.6 * mm, label = `ORDER ${n}`;
  const capY = cy + (n * (1 + 1 / Math.SQRT2) / 2) * k + 18 * mm;
  const text = textToStrokes(label, W / 2 - textWidth(label, cap) / 2, capY, cap).map((points) => ({ points, layer: 'drop' }));
  res = { ...res, lines: [...res.lines, ...text] };
  res = orderPlot(res);

  const svg = toSVG(res, { strokeColor: '#000000', strokeWidth: PEN_MM * mm, physicalWidth: '210mm', physicalHeight: '297mm' });
  const file = `condensation-${i + 1}-order-${n}.svg`;
  writeFileSync(join(outDir, file), svg);
  const t = measurePenTravel ? measurePenTravel(res) : null;
  summary.push({ file, n, seed, strokes: res.lines.length, travel: t });
});
console.log(JSON.stringify(summary, null, 1));
```

Why a scratch script and not `generateArctic` directly: `generateArctic` fits
the bounding box of the *inked* marks to the page. That is right for a single
sheet, but at low orders it makes the drop a different size on every sheet
and for every seed. This series needs the full diamond at one fixed physical
size, so the script calls the exported exact sampler (`shuffleAztec`) and the
class rule (`dominoClass`) and does the spine-and-weld and placement itself.
The sampler and the mark logic are the same as the module's.

## Wishes

- An `ArcticOptions.fit: 'diamond' | 'marks'` option (or an explicit
  lattice-units → px scale) so a fixed physical diamond size is possible
  without leaving the generator. Without it, any multi-order or multi-seed
  series has this problem.
- A CLI `arctic` command. The generator is currently web/core-only.
- `=`, `(`, `)` and italics in the stroke font, so captions could read
  `n = 162` or `AD(162)` instead of `ORDER 162`.
