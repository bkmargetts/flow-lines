# Concord

*Two random tilings of the same diamond, plotted one over the other in two transparent inks. Where they agree, the inks fuse to black.*

## Statement

The Aztec diamond of order 200 can be tiled with 40,200 dominoes in an
astronomically large number of ways. Domino shuffling picks one of them
exactly uniformly at random. The arctic circle theorem says that a picture
emerges anyway: near the corners the tiling locks into perfect brick
courses, inside the inscribed circle it stays disordered, and the boundary
between the two is a sharp curve. Nothing in the algorithm mentions a circle.

*Concord* asks two independent tilings (seeds 11 and 12) to draw the same
thing. Each one inks only its north-going dominoes. That gives a teardrop:
a solid frozen point at the apex that breaks up into scattered dashes across
the arc. Both tilings are registered to one lattice and plotted in two
transparent dye inks, Prussian blue and vermilion. The colour of each mark
then shows whether the two tilings agree:

- **Near-black**: both tilings put a domino here. The frozen tip is entirely
  this colour, because the theorem leaves chance no choice there.
- **Pure blue or pure vermilion**: only one tiling put a domino here.
- **Black dashes scattered inside the circle**: places where the two tilings
  happened to agree by chance.

Just under the tip, a few wavy lines in bare blue or red show where each
tiling's frozen region ended. The two boundaries are almost the same but
never quite, like two people tracing one coastline from memory.

**Why it survived the cull.** I started with a single-ink `dissolve` render
at order 220, which was already lovely. As a print, though, it was a
diagram of a theorem. Overprinting two seeds turns it into a picture about
agreement, and the meaning comes from the physical inks mixing, not from
anything in the SVG. I also tried three seeds in CMY, but the body broke up
into confetti and the agreement signal was lost. With two inks there is one
clear question with three possible answers (blue, red, black). Every
seed pair I tried looked almost the same at arm's length, which is the
theorem's point. Only up close are they different.

## Materials

- **Paper**: A3 (297 × 420 mm) hot-pressed cotton rag in a warm natural
  white, 300 gsm. For example Arches Aquarelle HP Natural White or Hahnemühle
  Museum Etching (approximately `#f1ead9`). Use a smooth surface so the 0.88 mm row pitch
  stays crisp, and a heavy sheet so it won't cockle under ~36 m of wet line.
- **Ink 1, Prussian blue** `#22356b`: a *transparent dye-based* fountain-pen
  ink, e.g. Diamine Prussian Blue.
- **Ink 2, vermilion** `#c4402a`: a transparent dye-based orange-red, e.g.
  Diamine Vermillion or Sailor Studio 573. **The piece depends on transparency.**
  Test both inks on an offcut first: a red stroke drawn over a dry blue
  stroke must go near-black/aubergine, not sit on top as red. Opaque
  pigment or gel inks (Micron, Uni-ball Signo) will NOT work.
- **Pens**: two fountain pens with an extra-fine nib in the plotter holder
  (Platinum Preppy 02 or Pilot Petit1 work well), or a 0.3 mm refillable
  technical pen. Line width ≈ 0.35 mm, one pen per ink.
- Low-tack tape and two registration corner marks pencilled on the bed.

## Process

1. Tape the sheet to the bed in portrait orientation, squared to the axes.
   Pencil a small L at two diagonal corners of the sheet edge on the bed
   so you can re-seat it if needed. Don't move the sheet between passes if you can avoid it.
2. **Pass 1, blue**: plot `concord-layer-1.svg` with the Prussian Blue pen.
   This includes the small plate caption at the bottom. Plot at moderate speed so the
   dense tip rows don't flood into each other.
3. **Let it dry completely**: at least 30 minutes, or an hour in humid weather.
   Dye inks re-wet, and a damp tip would turn brown and muddy instead of black.
   If you have one, use a hairdryer on low from 40 cm.
4. **Pass 2, vermilion**: plot `concord-layer-2.svg` with the vermilion pen
   on the same origin and without re-homing. The frozen tip's rows retrace
   the blue rows exactly. This is the step that makes the black.
5. Check registration at the apex. Every row should be a single dark line.
   If a row shows a blue edge beside the red, registration has slipped. A
   slip under ~0.15 mm reads as a slight richness and is acceptable.
6. Dry for 24 hours, then sign and number in graphite under the caption,
   bottom-right.
7. Float-mount on a white backing in a deep frame. The cream sheet
   edge should show. No mat.

## Plot settings

| | |
|---|---|
| Sheet | A3 portrait, 297 × 420 mm (SVG is tagged in mm, 4 px/mm viewBox) |
| Layers | `concord-layer-1.svg` (blue, 4,713 strokes) then `concord-layer-2.svg` (vermilion, 4,590 strokes) |
| Pen | 0.35 mm line, both layers |
| Lattice pitch | 0.88 mm (one domino unit) |
| Drop | apex at 56 mm from the top edge, 300 mm tall, ~250 mm wide; caption baseline ≈ 392 mm |
| Pen-down travel | ≈ 18 m per layer. Strokes are reorder-only (`orderPlot`), never chained, so every dash keeps its exact ends |
| Wobble | 0. The two layers must coincide exactly where the tilings agree |

`concord.svg` is the composited two-ink preview document (multiply blend).
It is for viewing, not plotting.

## Reproduction

From the repo root, after `pnpm install && pnpm build`, save the script
below as `concord.mjs` and run
`node concord.mjs concept-brainstorming/2026-12-08-0606`. It regenerates all
three SVGs byte-for-byte (sha256 prefixes: layer-1 `5f69a45e87b3bd2e`,
layer-2 `9fa5f2f951f37bfe`, composite `73a65f82c12dcbdf`). The preview:

```sh
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-08-0606/concord.svg \
  concept-brainstorming/2026-12-08-0606/preview.png --width 1600 --background '#f1ead9'
```

```js
// concord.mjs — "Concord": two exactly-uniform random domino tilings of the
// same Aztec diamond AD(200), each inked as its north-going class only, re-
// registered onto one shared lattice frame and plotted in two transparent inks.
// Where the tilings agree (the frozen tip, and scattered chance coincidences
// inside the arctic circle) the strokes are identical and the inks overprint
// to near-black; where they disagree each ink stands alone.
//   node concord.mjs <outDir>      (run from the repo root after `pnpm build`)
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';
const core = join(process.cwd(), 'packages', 'core', 'dist');
const { generateArctic, toSVG, orderPlot } = await import(join(core, 'index.js'));
const { textToStrokes, textWidth } = await import(join(core, 'stroke-font.js'));

const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });

const P = 4;                                  // px per mm
const W = 297 * P, H = 420 * P;               // A3 portrait
const ORDER = 200;
const SEEDS = [11, 12];                       // ink 1 (blue), ink 2 (vermilion)
const COLORS = ['#22356b', '#c4402a'];
const PEN_MM = 0.35;
const DROP_H = 300 * P;                       // apex → bottom of the arctic circle
const TOP = 56 * P;                           // apex height on the sheet
const K = DROP_H / (ORDER * (1 + Math.SQRT1_2)); // px per lattice unit

const layers = SEEDS.map((seed) => {
  const r = generateArctic({ width: W, height: H, seed, preset: 'dissolve', order: ORDER, wobble: 0, optimize: false });
  // generateArctic fits each tiling's own bbox, which varies with the liquid
  // region. Re-register on the deterministic frozen tip instead: apex row = min y,
  // lattice pitch = gap to the next row, apex x = centre of the top run.
  const ys = [...new Set(r.lines.flatMap((l) => l.points.map((p) => +p.y.toFixed(3))))].sort((a, b) => a - b);
  const y0 = ys[0], k = ys[1] - ys[0];
  const top = r.lines.filter((l) => Math.abs(l.points[0].y - y0) < 1e-3).flatMap((l) => l.points.map((p) => p.x));
  const x0 = (Math.min(...top) + Math.max(...top)) / 2;
  return r.lines.map((l) => ({
    points: l.points.map((p) => ({ x: W / 2 + ((p.x - x0) / k) * K, y: TOP + ((p.y - y0) / k) * K })),
  }));
});

// Plate caption, small, in the blue pen (the stroke font has no punctuation beyond "/").
const caption = 'CONCORD     TWO TILINGS OF AD 200     SEEDS 11 / 12';
const size = 2.6 * P;
for (const s of textToStrokes(caption, W / 2 - textWidth(caption, size) / 2, 392 * P, size)) {
  if (s.length > 1) layers[0].push({ points: s });
}

const svgOpts = { strokeWidth: PEN_MM * P, physicalWidth: '297mm', physicalHeight: '420mm' };
const all = [];
layers.forEach((lines, i) => {
  const name = `ink-${i + 1}`;
  const res = orderPlot({ lines: lines.map((l) => ({ ...l, layer: name })), width: W, height: H, seed: SEEDS[i] });
  writeFileSync(join(outDir, `concord-layer-${i + 1}.svg`), toSVG(res, { ...svgOpts, strokeColor: COLORS[i] }));
  all.push(...res.lines);
  console.log(name, res.lines.length, 'strokes');
});
writeFileSync(
  join(outDir, 'concord.svg'),
  toSVG({ lines: all, width: W, height: H, seed: SEEDS[0] }, {
    ...svgOpts,
    layerColors: { 'ink-1': COLORS[0], 'ink-2': COLORS[1] },
    layerBlend: { 'ink-1': 'multiply', 'ink-2': 'multiply' },
  })
);
```

## Wishes

- **Lattice-anchored framing for `generateArctic`**: an option to fit the
  *whole diamond* rather than the inked marks' bounding box. That would make
  different seeds land on the same lattice without the re-registration step
  above. The current fit drifts by a few mm between seeds because the
  dissolving edge sets the extent.
- **Agreement as an export**: given two tilings, emit three layers
  (both / only A / only B) so the "black" could be a third, real pen. That
  would make the piece work with opaque inks and on dark paper.
- A stroke-font with `·`, `—` and parentheses for plate captions.
