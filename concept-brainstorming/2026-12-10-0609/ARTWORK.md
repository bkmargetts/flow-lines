# Center Diamond

*Four opaque gels on black card, 297 × 297 mm. A quilt that pieced itself.*

![preview](preview.png)

## Artist statement

The Amish Center Diamond is one of the most austere designs in American
quilting. It is a square set on point inside a square, pieced in a few
saturated, unprinted colours against a dark ground. This piece is a
Center Diamond that nobody designed.

It is drawn from the repo's newest generator, `arctic`, which samples a
**uniformly random domino tiling of the Aztec diamond**. This is the
exact sampler (domino shuffling), not an approximation. Every one of
the ~19,700 dominoes here was placed by chance. The *arctic circle
theorem* (Jockusch–Propp–Shor, 1998) says what chance does anyway. Near
the four points of the diamond the tiling freezes into perfectly regular
brick courses, one orientation per corner. Inside the circle that the
diamond inscribes, it stays "liquid": all four kinds are mixed at
random. No circle appears anywhere in the code. It comes out of the
counting.

Each of the four domino classes is drawn as its own pen. In a frozen
corner the domino spines weld into long, unbroken rules of one colour,
so you get four solid fields: rose at the top, marigold at the right,
jade at the bottom and cornflower at the left. Inside the circle the
four inks break into short interlocking dashes, like a scrap quilt
worked from four bags of offcuts. The boundary between frozen and
liquid isn't smooth. It stair-steps in terraced courses, the way a
quilter's corner blocks step into a field. Up close the whole sheet
reads as woven cloth. From across the room it reads as a sphere sitting
in a diamond, which is the theorem, drawn.

**Why this survived the cull.** In 36 earlier sessions nobody had used
`arctic`. I rendered all four of its presets. `dissolve` (one class) is
elegant but reads as a diagram. `brick` is an even grey. `horizon` and
`weave` are halfway houses. Only inking all four classes in four
colours turns the theorem into a *composition*: four flat colour
fields, a busy centre and a hard curved edge. I then tested orders
100, 140, 150 and 180, and seeds 5, 7, 11, 23 and 31. Order 100 is
coarse and diagrammatic. At 180 the rules sit 0.6 mm apart, so a
0.4 mm gel closes the corners into flat colour and the weave is lost.
Order 140 keeps every spine legible at A3 viewing distance. Seed 11 gave
the roundest, most even circle with a clean staircase at the top. A
wobble of 1.0 px (≈0.25 mm), up from the default 0.35, lets the long
rules breathe like hand quilting instead of ruling them like a
spreadsheet. I chose black card over cream because Amish quilts are
dark-ground work, and opaque gel on black makes the frozen fields glow.

## Materials

- **Paper:** Stonehenge Black, 250 gsm (or Canson Mi-Teintes Touch
  black 355 gsm, smooth side). Cut to **297 × 297 mm**: one A3 sheet
  trimmed square, or cut from a full sheet. The plotter bed takes A3, so
  a 297 mm square fits.
- **Pens:** four opaque white-based gel pens, ~0.4 mm line (Sakura Gelly
  Roll Moonlight 06/08, Uni-ball Signo Angelic Colour, or similar). Match
  by colour, not by brand name:

  | Layer file | Field | Colour | Hex (preview) |
  |---|---|---|---|
  | `artwork-layer-1-w.svg` | left | cornflower / royal blue | `#5b74d6` |
  | `artwork-layer-2-s.svg` | bottom | jade / emerald green | `#3fb3a2` |
  | `artwork-layer-3-e.svg` | right | marigold / orange | `#e8963a` |
  | `artwork-layer-4-n.svg` | top | rose madder / deep rose | `#d0486a` |

- Low-tack drafting tape, scrap black card for pen tests.
- Optional binding: waxed linen thread (cream, `#e9e1cf`), a fine
  bookbinding awl and a needle.
- Presentation: float-mount on a black or charcoal backing board in a
  deep box frame, with no mat and 30 mm of shadow around the sheet.

## Process

1. Tape the 297 mm square to the bed at all four corners. **Don't
   move it again until all four layers are done.** The four layers share
   no strokes and register only through the sheet staying put.
2. Test each gel on scrap black card at the plot speed you will use.
   Gels skip if driven fast. Drop pen-down speed to ~60% of your usual
   fineliner setting, and make sure each pen flows before every layer.
3. Plot **layer 1 (cornflower)**, `artwork-layer-1-w.svg`.
4. Let it dry for **10 minutes**. Gel stays wet on sized card, and the
   next pen's travel can drag it.
5. Plot **layer 2 (jade)**, wait 10 minutes. Plot **layer 3
   (marigold)**, wait 10 minutes. Plot **layer 4 (rose)**. The order goes
   cool to warm so the warmest, most visible ink goes down last on the
   cleanest bed. Strokes of different layers only touch end-to-end and
   never overprint, so the order is not about mixing.
6. If a gel skipped, re-plot only that layer's SVG. The file is
   deterministic, so the retrace lands on the same lines. Wait one hour
   before handling.
7. *(Optional binding: the quilter's finish.)* Lightly pencil a square
   8 mm in from each edge. With the awl, pierce holes along it every
   6 mm from the back, on a cutting mat. Sew a single running stitch
   round the square in cream waxed linen, tie off on the back, then
   erase the pencil. This is the one stitch that makes the drawing a
   quilt.
8. Sign in pencil on the back. Float-mount.

## Plot settings

- Sheet 297 × 297 mm (custom size, square), no rotation. The drawing has
  a 24 mm clear margin, and the diamond's diagonals span 249 mm.
- Diamond order n = 140, so 19,740 dominoes and a lattice unit of
  ≈ 0.89 mm.
- One 0.4 mm pen per layer, four layers. About 2,250–2,320 strokes per
  layer and roughly 9 m of inked line per layer. The strokes are short
  in the centre, so expect many pen lifts. Strokes are pre-ordered with
  `orderPlot` (reorder only, never chained, so the domino ends stay
  crisp).
- `artwork.svg` is the four-colour composite on a dark background rect,
  for viewing only. **Plot the four layer files, not the composite.**

## Reproduction

`arctic` has no CLI command yet, so this is a scratch script over the
built core. From the repo root, after `pnpm install && pnpm build`, save
the script as `center-diamond.mjs` and run:

```sh
node center-diamond.mjs concept-brainstorming/2026-12-10-0609
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-10-0609/artwork.svg \
  concept-brainstorming/2026-12-10-0609/preview.png --width 2000
```

```js
// Center Diamond — run from the repo root after `pnpm install && pnpm build`:
//   node center-diamond.mjs concept-brainstorming/2026-12-10-0609
import { writeFileSync } from 'node:fs';
import { join, resolve } from 'node:path';
const { generateArctic, toSVG, toSVGLayers } = await import(resolve('packages/core/dist/index.js'));

const out = process.argv[2];
const PX = 4;               // px per mm in the drawing space
const SHEET = 297;          // mm, square sheet trimmed from A3/A2 stock
const W = SHEET * PX;
const PEN = 0.4 * PX;       // 0.4 mm opaque gel
const INKS = {              // preview approximations of the four gels
  'domino-n': '#d0486a',    // rose madder   — top field
  'domino-e': '#e8963a',    // marigold      — right field
  'domino-s': '#3fb3a2',    // jade          — bottom field
  'domino-w': '#5b74d6',    // cornflower    — left field
};
const PLOT_ORDER = ['domino-w', 'domino-s', 'domino-e', 'domino-n'];

const res = generateArctic({
  width: W, height: W, margin: 24 * PX,
  seed: 11, order: 140, marks: 'all', upright: false, wobble: 1.0,
});

const phys = { physicalWidth: `${SHEET}mm`, physicalHeight: `${SHEET}mm` };
for (const { layer, svg } of toSVGLayers(res, { strokeWidth: PEN, ...phys })) {
  const n = PLOT_ORDER.indexOf(layer) + 1;
  writeFileSync(join(out, `artwork-layer-${n}-${layer.replace('domino-', '')}.svg`), svg);
}
writeFileSync(join(out, 'artwork.svg'), toSVG(res, {
  strokeWidth: PEN, layerColors: INKS, includeBackground: true, backgroundColor: '#17161a', ...phys,
}));
console.log(res.lines.length, 'strokes');
```

Seed **11**, order **140**, marks `all`, upright `false`, wobble
**1.0**. I re-ran it and every SVG came out byte-identical.

## Wishes

- An `arctic` CLI command (`flow-lines arctic --order --marks --seed
  --split-layers`), so pieces like this don't need a scratch script.
- A **per-class order offset**: plotting each class from a *different*
  seed's tiling would let the frozen fields stay exact while the liquid
  centre deliberately misregisters, like four quilters each piecing a
  quarter.
- **Other regions than the Aztec diamond.** Uniform tilings of hexagons
  (lozenge tilings) give the same frozen/liquid phenomenon with an
  inscribed ellipse and three colours. That would be a natural companion
  plate in three inks.
