# Freeze-Up — four plates

*Freeze-Up I–IV (n = 8, 24, 72, 216).* Four A4 plates, white ink on black
card, hung in a single row left to right.

## Artist statement

*Freeze-up* is the week in autumn when open Arctic water turns to ice. These
four plates show something like it happening in mathematics.

Each plate is one exactly uniform random tiling of an Aztec diamond by
dominoes. Only one of the four domino orientations is inked, the "north"
class, as a horizontal bar. The plates differ only in how big the diamond is:
8, then 24, 72 and 216 rows of dominoes. Nothing else changes: same seed,
same rule, same sheet.

At n = 8 there is no structure, just fourteen heavy bars placed like a
hexagram or a line of Morse. At n = 24 the bars begin to stack near the top.
At n = 72 a frozen cap has formed, with a ragged shore of loose floes below
it. At n = 216 the cap is solid white, and its edge has become the exact
circular arc that the arctic circle theorem (Jockusch–Propp–Shor) predicts.
Below that edge the tiling stays liquid. The code never draws a circle and
has no shading. Order condenses out of chance only because the system got
bigger.

I kept this piece after the cull because the series makes that growth in
size into something you can see. The physical object makes the point a
second time: each plate is drawn with a finer nib than the one before it,
so the mark-making itself narrows from a fat paint-marker bar to a hairline
gel stroke. You read it the way you read a freezing sea, from scattered
pans to fast ice. It also helps that north is at the top.

Rejected along the way: four-ink "weave" compass roses (pretty, but they
read as a textile swatch), the two-pole "horizon" lens (a good single image
with no story), upright-square variants (the moon-like disc was handsome
but static), and a single A3 at n = 200. The single A3 was the strongest
lone image, but it is only the last frame of this sequence and loses the
idea.

## Materials

- **Paper:** 4 × A4 (210 × 297 mm) black card, 250–300 gsm, smooth/hot-press
  surface so gel ink sits up on it. Stonehenge Black 250 gsm or Canson
  Mi-Teintes Touch *Ivory Black* (425). Approx. #16181d.
- **Pens:** all opaque white (approx. #f4f2ec). One pen per plate:
  | Plate | Order n | Pen | Nominal width |
  |---|---|---|---|
  | I   | 8   | Posca PC-5M, white | 2.5 mm |
  | II  | 24  | uni-ball Signo UM-153 broad, white | 1.0 mm |
  | III | 72  | Sakura Gelly Roll 10, white | 0.5 mm |
  | IV  | 216 | Sakura Gelly Roll 05, white | 0.3 mm |
- Low-tack drafting tape, a scrap sheet of the same card for test strokes,
  four float mounts or one long 4-aperture mat in off-white (#e9e6df).

## Process

1. Cut or buy the four A4 black sheets. Tape each one square to the bed in
   portrait orientation (the SVGs are 210 × 297 mm, origin top-left).
2. **Plate I** (`freeze-up-i.svg`), Posca PC-5M: shake and prime the marker
   on scrap until the flow is even. Plot slowly (≤ 15 mm/s pen-down) so the
   paint lays down fully opaque. There are only 14 strokes. If any bar
   looks thin after drying (about 15 min), plot the file a second time
   without moving the sheet. Two coats of Posca are normal and do not
   change the geometry.
3. **Plate II** (`freeze-up-ii.svg`), Signo broad white: 77 strokes, normal
   speed. Let it dry for 10 min before un-taping.
4. **Plate III** (`freeze-up-iii.svg`), Gelly Roll 10: 603 strokes. Use a
   moderate speed (about 25 mm/s) because white gel skips when it is pushed.
5. **Plate IV** (`freeze-up-iv.svg`), Gelly Roll 05: 5,461 strokes and about
   13 m of line. Plot at about 20 mm/s. Lift the pen to check flow every
   ~2,000 strokes, or split the job if your plotter software allows. In the
   frozen cap the rules are 0.39 mm apart, so the 0.3 mm gel almost closes
   them into a solid white triangle. That is intended. Do not substitute a
   wider pen, or the arc's crisp edge floods. Let it dry for 30 min
   flat; white gel smears for a long time on black card.
6. Sign and number each plate lightly in pencil on the reverse:
   *Freeze-Up I/IV* … *IV/IV*, n = 8 / 24 / 72 / 216.
7. **Presentation:** hang I → IV in a single horizontal row with equal
   gaps (40–60 mm), either float-mounted separately or behind one long
   4-aperture mat. Plate IV goes on the right. The row reads as ice
   forming over time.

## Plot settings

- Paper: A4 portrait, 210 × 297 mm, ×4 sheets.
- Margin: 22 mm (the diamond fills the width; it is centred vertically).
- Pen widths: 2.5 / 1.0 / 0.5 / 0.3 mm (see table).
- Line totals: I 0.6 m · II 1.7 m · III 4.4 m · IV 13.1 m. Strokes are
  already reordered with `orderPlot` (no chaining, so the domino ends stay
  crisp).
- The SVGs are stroked black (#000) for the plotter. Colour comes only
  from the pen.

## Reproduction

Generator: core `generateArctic` (no CLI command exists). `preset:
'dissolve'` inks the north domino class only. Seed **3** for every plate;
only `order` changes. From the repo root, after `pnpm install && pnpm build`,
save this as `freeze-up.mjs` and run `node freeze-up.mjs <outDir>`:

```js
// Freeze-Up I–IV — run from the repo root after `pnpm install && pnpm build`:
//   node freeze-up.mjs <outDir>
import { writeFileSync } from 'node:fs';
import { resolve } from 'node:path';
const { generateArctic, toSVG, PAPER_SIZES, pageMetrics } =
  await import(resolve('packages/core/dist/index.js'));
const out = process.argv[2] ?? '.';
const m = pageMetrics(PAPER_SIZES.find((p) => p.id === 'a4'), 'portrait'); // 210×297 mm @ 3 px/mm
const SEED = 3;
const plates = [
  { roman: 'i',   order: 8,   penMm: 2.5 },
  { roman: 'ii',  order: 24,  penMm: 1.0 },
  { roman: 'iii', order: 72,  penMm: 0.5 },
  { roman: 'iv',  order: 216, penMm: 0.3 },
];
for (const p of plates) {
  const r = generateArctic({
    width: m.widthPx, height: m.heightPx, margin: 22 * m.pxPerMm,
    seed: SEED, preset: 'dissolve', order: p.order,
  });
  let len = 0;
  for (const l of r.lines) for (let i = 1; i < l.points.length; i++)
    len += Math.hypot(l.points[i].x - l.points[i-1].x, l.points[i].y - l.points[i-1].y);
  writeFileSync(`${out}/freeze-up-${p.roman}.svg`, toSVG(r, {
    strokeColor: '#000000', strokeWidth: p.penMm * m.pxPerMm,
    physicalWidth: `${m.widthMm}mm`, physicalHeight: `${m.heightMm}mm`,
  }));
  console.log(p.roman, `n=${p.order}`, `${r.lines.length} strokes`, `${(len / m.pxPerMm / 1000).toFixed(1)} m of line`);
}
```

Expected sha256:

```
447bad919b52f8f2861cbf56bc8453b2d5686cf54fabcf09cb83135585fc6ab2  freeze-up-i.svg
16f6603ce2fd5c9ac351f2fc9829709e07a21c173cb988ea014bfb69df7929c7  freeze-up-ii.svg
ca8204f903b29b91bdf6560bf6ed913a1f10684182398cd1e281247dc3fab66d  freeze-up-iii.svg
a1bd83ee9eb4bd85cbf2c80bd4f42cf8d1d83629c8d8c6cc64723668751c8bfc  freeze-up-iv.svg
```

Preview: each SVG was rasterised with
`node scripts/svg-to-png.mjs freeze-up-<r>.svg p-<r>.png --width 1000 --background '#16181d' --stroke '#f4f2ec'`,
then the four were placed in a row on an off-white ground (#e9e6df, 60 px
gutters) and downsampled ×0.5 with PIL to make `preview.png`. The
rasteriser draws a hairline for very fine pens, so plate IV's frozen cap
will look whiter on paper than in the preview.

## Wishes

- An `arctic` CLI command (and `--split-layers` per domino class), so the
  series can be reproduced from the command line instead of a scratch script.
- A mark choice that inks one class *other than north* (e.g. `marks: 's'`),
  so the frozen cap can be placed at any pole without a post-transform.
- An option to keep the domino scale fixed and grow the diamond (fixed
  lattice unit in mm), for a companion series where the plates themselves
  get bigger instead of the marks getting finer.
