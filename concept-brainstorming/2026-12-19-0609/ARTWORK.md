# Long-Range Order

*Six uniformly random domino tilings of the Aztec diamond, orders 4 to 128.
Two inks on warm white, A3 portrait.*

## Statement

Nobody drew the circle.

Each diamond is tiled at random with dominoes: every possible tiling is
exactly as likely as every other, sampled by domino shuffling. Horizontal
dominoes are inked in indigo and vertical ones in vermilion, so here colour
just means which way a domino lies. At order 4 the result is a loose
pinwheel of a dozen strokes, a glyph. At 8 and 16 it is a tartan with no
plan. By 32 the corners have started to stiffen, and at 64 and 128 something
nobody put there shows up: the four corners freeze into pure brick courses
(indigo above and below, vermilion left and right), and the disorder is held
inside a circle with a remarkably sharp edge. This is the arctic circle
theorem (Jockusch–Propp–Shor, 1998). The program never mentions a circle.
It only appears because the numbers get large.

The plate reads like a natural-history page, *the growth of a crystal*,
except that the subject is a law of large numbers. I kept it because it
works at two distances. From across the room it is six diamonds slowly
changing into a target. Up close, every panel is honest hand-sized line
work: short strokes, two pens, the paper doing half the job.

**Why this survived the cull.** This was the first studio session on the new
Arctic generator. Things I rejected along the way:

- a single huge four-ink diamond (pretty, but it read as a quilt test);
- the one-ink `dissolve` mass, which was striking but is a one-liner;
- a four-ink version of this same plate: the four classes mixed into mud
  inside the circle, and the drawing lost the thing it is about;
- the one-ink sequence, where the small orders went nearly empty.

Two inks tied to orientation was the version where colour *explains*
something: the frozen corners separate by colour as well as by direction.

## Materials

- **Paper:** A3 (297 × 420 mm) smooth warm-white bristol or hot-press,
  250–300 gsm. Suggested: Stonehenge Warm White 250 gsm, or Fabriano
  Artistico Hot Press Traditional White 300 gsm. The preview approximates it
  as `#f3efe6`. Use a smooth surface: the order-128 panel has strokes at
  about 0.44 mm pitch, and tooth will break them up.
- **Pen 1 (indigo):** a 0.18–0.20 mm technical pen loaded with an indigo
  drawing ink, for example a Rotring Isograph 0.18 with Rohrer & Klingner
  Zeichentusche *Indigo*. Target colour `#24306a`. If you need something
  disposable instead, use a Sakura Pigma Micron 005 in Blue; it will look
  brighter.
- **Pen 2 (vermilion):** the same pen type and width with a warm
  vermilion/brick drawing ink, for example Rohrer & Klingner Zeichentusche
  *Zinnober* (vermilion). Target colour `#a8442a`. Disposable fallback:
  Pigma Micron 005 in Red or Burnt Orange.
- Low-tack drafting tape and a soft (2B) pencil.
- For mounting: a float mount on a warm-white backing inside a 50 × 70 cm
  frame (about 10 cm of air around the sheet), or a standard A3 mount with
  an 8 cm border.

## Process

1. Tape the sheet square to the plotter bed at all four corners. **Do not
   move it** until both passes are finished; the two inks must register.
2. Fit Pen 1 (indigo). Plot `artwork-layer-1-indigo.svg` at 100 %, with
   the origin at the top-left of the A3 sheet (the SVG is exactly 297 ×
   420 mm and has margins built in). This pass draws every horizontal
   domino plus the title and plate numbers.
3. Let it dry for at least 20 minutes. Drawing ink will lift under a pen
   that crosses it while wet, and in the order-128 panel vermilion dashes
   sit only half a millimetre from the indigo rules.
4. Fit Pen 2 (vermilion) without disturbing the sheet. Plot
   `artwork-layer-2-vermilion.svg`. This pass draws every vertical domino
   plus the subtitle.
   - The two inks never overlap: each domino belongs to exactly one pass.
     So a slight misregistration (≤ 0.3 mm) is harmless and gives the
     liquid centres a faint woven shimmer. Anything larger opens visible
     gaps in the panels at orders 4–16.
5. Let it dry overnight. Below the bottom-right corner, sign and number it
   in 2B pencil in the margin, under the subtitle line: *n / edition*.
   If you print the edition, vary the seed per print (see
   *Reproduction*): every print in the edition is a different random
   tiling of the same law.
6. Float mount. Hang it at eye level; the order-128 panel should sit
   roughly at eye height.

## Plot settings

| | |
|---|---|
| Sheet | A3 portrait, 297 × 420 mm, no tiling |
| Margins | built into the composition (about 24 mm sides, 26 mm top) |
| Pens | 2 × 0.18–0.20 mm technical pen (SVG preview stroke 0.2 mm) |
| Layer order | 1 indigo (horizontals + title) → 2 vermilion (verticals + subtitle) |
| Strokes | about 5,350 indigo and 5,370 vermilion |
| Pen-down length | about 15.1 m indigo and 14.7 m vermilion |
| Pen-up travel | about 13.5 m per pass (already reordered with `orderPlot`) |
| Speed | use a moderate draw speed for the order-128 panel; its frozen corners are long rules at 0.44 mm pitch |

`artwork.svg` is a combined two-colour reference file. Plot only the two
layer files.

## Reproduction

Build once from the repo root (`pnpm install && pnpm build`), then run:

```sh
node long-range-order.mjs concept-brainstorming/2026-12-19-0609
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-19-0609/artwork.svg \
  concept-brainstorming/2026-12-19-0609/preview.png --width 1600 --background '#f3efe6'
```

The script below is self-contained. Save it as `long-range-order.mjs` and
run it from the repo root; it writes all three SVGs, and two runs produce
byte-identical files. Panel *i* (0–5) uses seed `SEED + i` with `SEED = 1`.
For an edition, change `SEED` per print.

```js
// long-range-order.mjs — "Long-Range Order": six uniformly random domino
// tilings of the Aztec diamond, orders 4 → 128, one plate. Horizontal
// dominoes (N + S classes) in indigo, vertical (E + W) in vermilion, so
// colour = orientation. Run from the repo root after `pnpm build`:
//   node long-range-order.mjs <outDir>
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const core = join(process.cwd(), 'packages', 'core', 'dist');
const { generateArctic, toSVG, toSVGLayers, orderPlot, measurePenTravel } = await import(join(core, 'index.js'));
const { textToStrokes, textWidth } = await import(join(core, 'stroke-font.js'));

const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });

const PXPMM = 4;
const mm = (v) => v * PXPMM;
const SHEET_W = 297; // A3 portrait
const SHEET_H = 420;
const SEED = 1; // panel i uses SEED + i

const INK = { 'ink-indigo': '#24306a', 'ink-vermilion': '#a8442a' };
const CLASS_TO_INK = {
  'domino-n': 'ink-indigo',
  'domino-s': 'ink-indigo',
  'domino-e': 'ink-vermilion',
  'domino-w': 'ink-vermilion',
};

const ORDERS = [4, 8, 16, 32, 64, 128];
const CELL = 112;
const GX = (SHEET_W - 2 * CELL) / 3;
const TOP = 26;
const GY = 14;

const lines = [];
const addText = (text, x, y, size, layer, align = 'left') => {
  let ox = mm(x);
  if (align === 'center') ox -= textWidth(text, mm(size)) / 2;
  if (align === 'right') ox -= textWidth(text, mm(size));
  for (const s of textToStrokes(text, ox, mm(y), mm(size))) if (s.length >= 2) lines.push({ points: s, layer });
};

ORDERS.forEach((order, i) => {
  const cx = GX + (i % 2) * (CELL + GX);
  const cy = TOP + Math.floor(i / 2) * (CELL + GY);
  const r = generateArctic({
    width: mm(CELL), height: mm(CELL), seed: SEED + i, order, marks: 'all', upright: false, wobble: 0.35,
  });
  for (const l of r.lines) {
    lines.push({ layer: CLASS_TO_INK[l.layer], points: l.points.map((p) => ({ x: p.x + mm(cx), y: p.y + mm(cy) })) });
  }
  // plate number in the empty lower-left triangle of each cell
  addText(String(order), cx + 2, cy + CELL - 6, 3.2, 'ink-indigo');
});

addText('LONG-RANGE ORDER', GX, 404, 3.2, 'ink-indigo');
addText('UNIFORM DOMINO TILINGS OF THE AZTEC DIAMOND, ORDER 4 TO 128', SHEET_W - GX, 404, 2.4, 'ink-vermilion', 'right');

const result = orderPlot({ lines, width: mm(SHEET_W), height: mm(SHEET_H), seed: SEED });
const svgOpts = {
  strokeWidth: mm(0.2),
  physicalWidth: `${SHEET_W}mm`,
  physicalHeight: `${SHEET_H}mm`,
  preserveLayerOrder: true,
};
writeFileSync(join(outDir, 'artwork.svg'), toSVG(result, { ...svgOpts, layerColors: INK }));
const layers = toSVGLayers(result, { ...svgOpts, layerColors: INK });
const names = { 'ink-indigo': 'artwork-layer-1-indigo.svg', 'ink-vermilion': 'artwork-layer-2-vermilion.svg' };
for (const { layer, svg } of layers) writeFileSync(join(outDir, names[layer]), svg);
for (const layer of Object.keys(INK)) {
  const sub = { ...result, lines: result.lines.filter((l) => l.layer === layer) };
  const t = measurePenTravel ? measurePenTravel(sub) : null;
  console.log(layer, sub.lines.length, 'strokes', t ? JSON.stringify(t) : '');
}
```

## Wishes

- An `arctic` CLI command, or Arctic support in `flow-lines stack`
  recipes, so this piece could be reproduced with a one-line command
  instead of a scratch script.
- A per-class layer *remap* option on the Arctic generator
  (`layerMap: { n: 'a', s: 'a', e: 'b', w: 'b' }`), so that the
  "colour = orientation" two-pen split is a native option.
- An `=` glyph in the stroke font, so captions could read "n = 128".
