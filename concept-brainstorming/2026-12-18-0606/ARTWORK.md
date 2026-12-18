# Antipodes

*Two inks, one random tiling. A3 portrait, 2-pen plot.*

## Artist statement

Take a diamond-shaped board and cover it with dominoes, choosing
uniformly at random among every possible way to do it. Nothing in that
rule mentions a circle. Even so, once the board is big enough a circle
appears. The four corners freeze into perfect brick courses, and only
the region inside the inscribed circle stays disordered (the *arctic
circle theorem*, Jockusch–Propp–Shor). This sheet is one such tiling
with 40,200 dominoes (Aztec diamond of order 200). It was sampled
exactly by domino shuffling, so it is a true draw from that set of
tilings and not an approximation.

Only the two horizontal domino classes are inked, each in its own pen.
The *north* class, in indigo, welds into solid rules at the top pole.
The *south* class, in burnt sienna, does the same at the bottom pole.
The east and west poles belong to the two vertical classes, which are
left as bare paper, so the diamond's side corners fall away and what
remains is a lens. Across the disordered middle the two inks break into
short dashes and blend optically into a warm grey-violet. The
mathematics guarantees something no hand plotter could promise: **the
two pens never touch.** Each domino belongs to exactly one class, so
every stroke of one ink sits in a cell the other ink can never use.
The two pens draw two separate opposites that interlock completely and
never meet.

Why this one survived: it was the first render from this session that
reads at gallery distance *and* rewards close inspection. From across
the room it is a single calm form that shades from cold to warm, like a
seed, a lantern or a planet with two hemispheres. Up close, the edges of
the frozen caps are jagged white ridgelines like a mountain skyline,
traced by paper the tiling left empty, and the middle is a shimmering
weave of two colours. None of the shading was programmed; all of it
comes from counting. This is also the first piece from the new Arctic
generator in this studio.

Discarded on the way:
- the single-class "dissolve" teardrop. It was handsome but read as a
  diagram of one idea.
- the four-class "weave" in four inks. A muddy, overcrowded centre.
- the 45°-turned "upright" square. The frozen regions became corner
  wedges with no figure, and the form was lost.
- order 230. Finer, but at 0.3 mm the caps fill in and lose the
  hairline paper between rules that makes them shimmer.
- order 170. The dashes get coarse enough to read as Morse code.

## Materials

- **Paper:** A3 (297 × 420 mm) hot-press cotton rag in a warm off-white,
  ~300 gsm. Reference: Arches Aquarelle Hot Pressed 300 gsm, Natural
  White, or Stonehenge Warm White 250 gsm. Hex approximation `#f4efe3`.
  It needs a hard, smooth surface: 9,300 short dashes at 0.3 mm will
  feather on anything soft.
- **Pen 1 (north):** Indigo, `#1b2a4a`. A 0.30 mm technical pen
  (Rotring Isograph 0.30) filled with a lightfast indigo or blue-black
  drawing ink (e.g. Rohrer & Klingner Zeichentusche *Indigo*, or Sakura
  Pigma Micron 03 *Blue-Black* as a disposable alternative).
- **Pen 2 (south):** Burnt sienna, `#9a3b1f`. Same 0.30 mm pen body,
  cleaned, filled with a pigment burnt-sienna drawing ink (e.g. Winsor &
  Newton Drawing Ink *Burnt Sienna*, or Sakura Pigma Micron 03 *Sepia*
  at a push. It is browner, so the poles sit closer together).
- Low-tack drafting tape, a soft graphite pencil (HB) for signing,
  glassine interleaf.
- **Presentation:** float-mounted in a deep box frame with a 50 mm warm
  white surround, so the bare A3 margins stay part of the piece.

## Process

1. Tape the A3 sheet to the plotter bed at all four corners, portrait,
   squared to the bed axes. Mark the bed with two small tape corner
   stops at the paper's top-left so the sheet can't creep between passes.
   **Don't move the sheet between pens.** Registration matters more than
   usual here. The two inks are designed to sit in complementary cells
   only ~0.27 mm apart, so a shift of half a millimetre makes them
   collide and the guarantee that they never touch is lost.
2. Plot `artwork-layer-1-indigo.svg` with the indigo 0.30 mm pen at
   moderate speed (dashes are short. Slow the pen-down acceleration if
   the plotter supports it, so dash starts don't blob).
3. Let it dry **20 minutes** without touching the sheet (pigment inks
   on hot-press stay wet in the dense north cap).
4. Swap to the burnt-sienna pen, keeping the same origin, and plot
   `artwork-layer-2-burnt-sienna.svg`.
5. Dry 1 hour. Remove the tape by peeling outward, away from the image.
6. In HB pencil, below the lens and to the right, write
   *Antipodes — AD(200), seed 1218* and sign. Edition on the left
   (suggested edition 12 + 2 AP. Every print in the edition is the same
   seed, so the edition is the same tiling plotted again).
7. Interleave with glassine and float-mount in a box frame.

*Variant for a series:* the same script with a different `SEED` gives a
different but equally valid tiling with the same arctic circle. A row
of three seeds hung together shows that the large form is fixed and only
the fine grain changes.

## Plot settings

| | |
|---|---|
| Sheet | A3 portrait, 297 × 420 mm |
| Image | lens 229 × 229 mm bounding box (diamond tips top/bottom), 34 mm side margins, centred at 45 % of sheet height (slightly above centre, print-style) |
| Pens | 2 × 0.30 mm. Layer 1 indigo, layer 2 burnt sienna |
| Strokes | indigo 4,714 · burnt sienna 4,618 |
| Line drawn | ~11.9 m per pen (~23.8 m total) |
| SVG units | 4 px per mm, physical size declared as 297mm × 420mm |
| Plot order | already pen-travel ordered by the generator (`orderPlot`). Do **not** run a path-merging optimiser over it, because welding would round-cap the crisp domino ends |

`artwork.svg` is the two layers combined in their colours, for viewing
only. Plot the two per-layer files.

## Reproduction

Arctic has no CLI command, so this calls the core `generateArctic`
directly (`marks: 'horizontals'`, order 200, seed **1218**), offsets it
onto the A3 sheet, and splits the two pen layers. Build the repo, save
this as `antipodes.mjs` **in the repo root**, and run:

```sh
pnpm install && pnpm build
node antipodes.mjs concept-brainstorming/2026-12-18-0606
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-18-0606/artwork.svg \
  concept-brainstorming/2026-12-18-0606/preview.png --width 1600 --background '#f4efe3'
```

The output was checked byte-for-byte against a second run.

```js
// antipodes.mjs — "Antipodes": one exactly-uniform random domino tiling of
// the Aztec diamond AD(200), split into its two horizontal domino classes,
// one ink each, on an A3 portrait sheet.
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const core = await import(join(process.cwd(), 'packages', 'core', 'dist', 'index.js'));
const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });

const PX = 4;                       // px per mm
const W = 297 * PX, H = 420 * PX;   // A3 portrait
const SIDE = 34 * PX;               // side margin → 229 mm lens
const CY = 0.45 * H;                // lens centre, slightly above the middle
const SEED = 1218, ORDER = 200;

const box = W - 2 * SIDE;
const r = core.generateArctic({ width: box, height: box, margin: 0, seed: SEED, order: ORDER, marks: 'horizontals' });
const dy = CY - box / 2;
const lines = r.lines.map((l) => ({ ...l, points: l.points.map((p) => ({ x: p.x + SIDE, y: p.y + dy })) }));

const INKS = { 'domino-n': ['1-indigo', '#1b2a4a'], 'domino-s': ['2-burnt-sienna', '#9a3b1f'] };
const svgOpts = { strokeWidth: 0.3 * PX, physicalWidth: '297mm', physicalHeight: '420mm' };
for (const [layer, [name, colour]] of Object.entries(INKS)) {
  const res = { width: W, height: H, seed: SEED, lines: lines.filter((l) => l.layer === layer) };
  writeFileSync(join(outDir, `artwork-layer-${name}.svg`), core.toSVG(res, { ...svgOpts, strokeColor: colour }));
  const len = res.lines.reduce((s, l) => s + l.points.slice(1).reduce((a, p, i) => a + Math.hypot(p.x - l.points[i].x, p.y - l.points[i].y), 0), 0);
  console.log(name, res.lines.length, 'strokes', (len / PX / 1000).toFixed(1), 'm of line');
}
writeFileSync(join(outDir, 'artwork.svg'), core.toSVG({ width: W, height: H, seed: SEED, lines },
  { ...svgOpts, layerColors: { 'domino-n': INKS['domino-n'][1], 'domino-s': INKS['domino-s'][1] } }));
```

## Wishes

- **A `flow-lines arctic` CLI command** (with `--split-layers`, so the
  per-class pens come straight out), plus a `--marks` option that takes
  any subset of classes (`n,s`, `e,w`, `n,e`…). The `horizontals` subset
  exists, but `verticals` or a diagonal pair (N+E, whose frozen caps
  would meet at a corner) can only be had by filtering layers by hand.
- **Placement inside the page box** (an `anchor`/`offsetY` option) for
  generators that fit a square figure. Every portrait composition
  currently has to re-offset lines in a script.
- **Arctic order above 260**, for a 2×2 tiled A2 version where each A3
  panel keeps the 0.5 mm cell pitch.
