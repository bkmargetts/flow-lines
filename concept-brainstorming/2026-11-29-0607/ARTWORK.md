# Meltwater

*Two inks on hot-press watercolour paper, one of them made to run. A3 portrait, 2026.*

## Statement

A single drop, point up, hangs on the sheet. Its tip is solid ice: ruled
courses of navy so tightly packed they read as one dark mass. Partway down,
the ice ends along a ragged, glacier-front edge threaded with channels of
bare paper, and below it the drop turns to melt — short blue dashes that
loosen, thin out and finally run off the bottom of the form, with the odd
floe of navy still adrift in the water.

Nobody drew a drop. The picture is one random tiling of an *Aztec diamond*
by 57,840 dominoes. It is sampled exactly and uniformly by domino shuffling,
and only the dominoes of one orientation class are inked, as spines. The
**arctic circle theorem** (Jockusch–Propp–Shor) says such a tiling has to
*freeze* into perfect brickwork near the corners and stay *liquid* (disordered)
inside an inscribed circle. Mathematicians really do call the two phases
"frozen" and "liquid". Where the inked class is frozen, its spines weld into
long unbroken rules (the ice). Inside the circle they never weld, so they
stay as short dashes (the melt). The rounded body of the drop is the arctic
circle. It shows up without being drawn, because a shape is forced by
counting.

This piece survived the cull because the process makes the theorem physical.
The drawing is split along the phase boundary into two plot layers. The
frozen layer goes down in a **waterproof pigment** pen. The liquid layer goes
down in a **water-soluble** fineliner. Then the sheet is tilted and washed
with clean water. Water can't touch the ice, so it stays exactly as the
mathematics left it, every paper channel in the glacier front intact. The
melt dissolves, bleeds and runs downhill, and pools as a watercolour
tide-line at the bottom of the drop. The ink does what the theorem describes.

It went up against the other arctic looks (the four-class "compass" weave,
the two-pole "horizon", the brick outline) and a cropped landscape reading of
the same tiling. They were either diagrams or muddy. The one-class drop was
the only one that read as an *image* first and as mathematics second.

## Materials

- **Paper:** Arches Aquarelle **Hot Press**, 300 gsm (140 lb), natural white,
  **A3 (297 × 420 mm)**, portrait. Hot press keeps the plotted rules crisp,
  and 300 gsm takes the wash without cockling badly.
- **Pen 1 (frozen / ice):** Sakura **Pigma Micron 03** (0.35 mm), **Blue Black**
  (≈ `#1c2740`). Archival pigment, fully waterproof once dry.
- **Pen 2 (liquid / melt):** STABILO **point 88** fineliner (0.4 mm),
  **Ultramarine** (≈ `#2f5fae`). Water-based dye ink that re-wets and bleeds
  readily. (Any water-soluble blue fineliner will do. Test it on an offcut
  first: a stroke should lift into a soft bloom under a wet brush.)
- **Wash:** clean, cool water; a size 8–10 round or a small mop brush; paper
  towel.
- **Other:** low-tack artist's tape, a rigid board (MDF or gatorboard) the
  sheet can be taped to and tilted, a book or wedge to prop it at ~20°, and
  a hairdryer (optional, on cool).
- **Presentation:** float-mounted in a deep white box frame with ≥ 60 mm
  of mat around the sheet, so the deckle-free edges and the slight
  cockle of the wash read as a made object.

## Process

1. **Prepare.** Tape the A3 sheet to the board along all four edges with
   low-tack tape (≈ 5 mm overlap; the drawing keeps ≥ 12 mm clear of every
   edge). Mount the board on the plotter bed. **The sheet must not move
   between steps 2 and 3.** Both SVGs share one coordinate frame, so
   registration only holds if the sheet stays put.
2. **Plot the ice:** `artwork-1-frozen.svg` with the **Pigma Micron 03 Blue
   Black**. These are the long welded rules of the frozen cap, plus the
   scattered floes (any run of ≥ 5 welded dominoes) adrift in the melt.
   375 strokes, about 8.7 m of line.
3. **Let it cure.** Wait **at least 30 minutes** (an hour is better) so
   the pigment ink is fully waterproof before any water comes near it.
4. **Plot the melt:** swap to the **STABILO point 88 Ultramarine** and plot
   `artwork-2-liquid.svg`: 6,339 short dashes, about 15.3 m of line.
   Without the ice cap it looks like a cloud of blue dashes sitting tight
   under the navy edge. Allow 15 minutes to dry.
5. **Take the board off the plotter** with the sheet still taped. Prop the top
   edge up so the board leans at **about 20°**, tip of the drop uphill.
6. **The wash.** Load the brush with clean water. Starting **just below
   the glacier front** (the ragged navy edge, roughly one third of the way
   down the drop), lay horizontal strokes of water across the drop's
   width and work downward. Stay inside the silhouette the dashes make:
   don't wet the bare paper outside the drop, and don't go back over areas
   you've already wetted. Keep the strokes wet enough that a bead forms
   along the lower edge, and let gravity carry the dissolved blue down into
   it. Running over the navy ice is harmless (it's waterproof), but don't
   scrub it.
7. **The tide-line.** When the bead reaches the round bottom of the drop,
   **stop and leave it alone.** Let it dry where it is, so the pooled pigment
   dries into a darker watercolour edge that traces the bottom of the
   arctic circle. If it threatens to run past the drop, touch the very tip
   of a twisted paper towel to the bead to lift a little water. Don't blot
   the sheet.
8. **Dry flat-ish.** Leave the board at a low tilt (~5°) to dry naturally,
   2–3 hours. Don't use heat while it's wet, or the bloom edges go hard and
   mechanical. Once it's fully dry, peel the tape away from the sheet at a
   low angle.
9. **Sign** lower right in pencil, below the drop. Title on the verso.
10. **Edition note.** Each wash is unique: the plotted geometry is identical
    every time, and the water is not. An edition is "same tiling, different
    weather". Number the impressions as monoprints (1/1, 2/2 …). Don't call
    them a uniform edition.

## Plot settings

| | |
|---|---|
| Sheet | A3, 297 × 420 mm, **portrait** |
| Coordinate frame | 4 px/mm, viewBox `0 0 1188 1680`, physical size tagged `297mm × 420mm` |
| Drawing extent | ≈ 12 mm side margins, ≈ 47 mm top and bottom (drop fitted to a centred 92 % virtual sheet) |
| Layer 1 | `artwork-1-frozen.svg`: 375 strokes, ≈ 8.7 m, Pigma Micron 03 (0.35 mm) |
| Layer 2 | `artwork-2-liquid.svg`: 6,339 strokes, ≈ 15.3 m, STABILO point 88 (0.4 mm) |
| Ordering | each layer pen-travel ordered with core `orderPlot` (reorder only, no chaining, so every domino spine keeps its crisp ends) |
| Speed | moderate (≈ 40–60 mm/s drawing) for the Micron. The fineliner can go faster, but its many short dashes are dominated by pen lifts, so set a quick, short pen-up/down |
| Estimated time | ice ≈ 15 min. Melt ≈ 60–90 min (pen lifts dominate) |

## Reproduction

From the repo root, after `pnpm install && pnpm build` (at commit
`ff624a2` or any later commit where the `arctic` generator's output is
unchanged), run the script below with the run folder as its argument:

```sh
node meltwater.mjs concept-brainstorming/2026-11-29-0607
```

This writes `artwork-1-frozen.svg` and `artwork-2-liquid.svg` byte-for-byte.
Generator settings: `generateArctic({ seed: 3, order: 240, marks: 'one',
margin: 0 })` on a 92 % virtual A3 page (1092.96 × 1545.6 px), translated to
the centre of the 1188 × 1680 px sheet. Default wobble (0.35 px). The frozen
layer is every welded run of ≥ 5 dominoes plus every rule that spans the cap
from wall to wall.

```js
// meltwater.mjs — "Meltwater": one exactly-uniform random domino tiling of
// the Aztec diamond AD(240), seed 3, inked by a single domino class (the
// arctic generator's 'one' marks), split into two plot layers:
//   frozen — welded runs of >= 5 dominoes, plus every rule that spans the
//            frozen cap wall-to-wall (the ice);
//   liquid — every shorter run (the melt).
// Usage: node meltwater.mjs <outDir>   (run from the repo root after pnpm build)
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const { generateArctic, orderPlot, toSVG } = await import(
  join(process.cwd(), 'packages', 'core', 'dist', 'index.js')
);
const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });

const PX = 4;                      // px per mm
const W = 297 * PX, H = 420 * PX;  // A3 portrait
const SEED = 3, ORDER = 240, FIT = 0.92, MIN_FROZEN = 5;

// The generator fits the drawing's bounding box to the page; fit it to a
// 92%-size virtual page centred on the sheet so the drop keeps a generous
// paper margin (≈12 mm sides, ≈47 mm top/bottom).
const VW = W * FIT, VH = H * FIT;
const r = generateArctic({ width: VW, height: VH, margin: 0, seed: SEED, order: ORDER, marks: 'one' });
const ox = (W - VW) / 2, oy = (H - VH) / 2;
const lines = r.lines.map((l) => ({ ...l, points: l.points.map((p) => ({ x: p.x + ox, y: p.y + oy })) }));

const len = (l) => {
  let L = 0;
  for (let i = 1; i < l.points.length; i++)
    L += Math.hypot(l.points[i].x - l.points[i - 1].x, l.points[i].y - l.points[i - 1].y);
  return L;
};
const Ls = lines.map(len);
const d = Math.min(...Ls);                          // one domino spine
let T = { x: 0, y: Infinity };                       // the drop's tip
for (const l of lines) for (const q of l.points) if (q.y < T.y) T = q;
const onWall = (q, side) => Math.abs(q.y - T.y - side * (q.x - T.x)) < d * 1.1;
const spansCap = (l) => {
  const xs = l.points.map((q) => q.x);
  const a = l.points[xs.indexOf(Math.min(...xs))];
  const b = l.points[xs.indexOf(Math.max(...xs))];
  return onWall(a, -1) && onWall(b, 1);
};
const frozen = [], liquid = [];
lines.forEach((l, i) => (Ls[i] >= MIN_FROZEN * d * 0.95 || spansCap(l) ? frozen : liquid).push(l));

const svg = (ls, layer) =>
  toSVG(orderPlot({ lines: ls.map((l) => ({ ...l, layer })), width: W, height: H, seed: SEED }), {
    strokeWidth: 0.35 * PX,
    physicalWidth: '297mm',
    physicalHeight: '420mm',
  });
writeFileSync(join(outDir, 'artwork-1-frozen.svg'), svg(frozen, 'frozen'));
writeFileSync(join(outDir, 'artwork-2-liquid.svg'), svg(liquid, 'liquid'));
console.log(`frozen ${frozen.length} strokes, liquid ${liquid.length} strokes`);
```

`preview.png` is a **simulation**, not a plot. The liquid layer is drawn
twice: once softened (0.7 px blur, 75 % opacity), and once with a
downward-smeared copy (`feGaussianBlur stdDeviation="2.5 14"`, `dy=12`,
55 % opacity) to suggest the wash. The ice sits crisp on top. Paper is
`#f6f2e8`. To regenerate it, save the script below as `preview.mjs` and run
`node preview.mjs concept-brainstorming/2026-11-29-0607 preview.svg` then
`node scripts/svg-to-png.mjs preview.svg concept-brainstorming/2026-11-29-0607/preview.png --width 1400`:

```js
// preview-only composite: simulates the wet wash on the liquid layer
import { readFileSync, writeFileSync } from 'node:fs';
const [dir, out] = process.argv.slice(2);
const body = (f, c) => readFileSync(`${dir}/${f}`, 'utf8').replace(/^[\s\S]*?<svg[^>]*>/, '').replace(/<\/svg>\s*$/, '').replace(/stroke="#000000"/g, `stroke="${c}"`);
const liquid = body('artwork-2-liquid.svg', '#2f5fae');
const frozen = body('artwork-1-frozen.svg', '#1c2740');
const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="297mm" height="420mm" viewBox="0 0 1188 1680">
<defs>
 <filter id="wash" x="-10%" y="-10%" width="120%" height="130%"><feGaussianBlur stdDeviation="2.5 14"/><feOffset dy="12"/></filter>
 <filter id="bleed"><feGaussianBlur stdDeviation="0.7"/></filter>
</defs>
<rect width="1188" height="1680" fill="#f6f2e8"/>
<g filter="url(#wash)" opacity="0.55">${liquid}</g>
<g filter="url(#bleed)" opacity="0.75">${liquid}</g>
<g>${frozen}</g>
</svg>`;
writeFileSync(out, svg);
```

## Wishes

- **Phase-aware layer tags in `arctic`.** The generator could tag every
  stroke as frozen or liquid itself (from weld length, or from the exact
  local height-function slope), so `--split-layers` gives this split
  without a scratch script. Right now the split is reconstructed from
  stroke length and cap geometry.
- **An `arctic` CLI command.** It's core- and web-only at the moment. A CLI
  would bring `--paper`, `--split-layers` and `--tile`. A 2×2 A3 tiling of
  AD(500) would be a remarkable wall piece.
- **Fit to the diamond, not the ink.** `generateArctic` fits the bounding
  box of the *inked* marks, so a one-class drawing and a four-class
  drawing of the same tiling land at different scales. Pinning the fit to
  the full diamond would allow exact overprinting of different class
  subsets from the same seed (e.g. a third, pale-grey pass of the opposite
  class as "ground").
