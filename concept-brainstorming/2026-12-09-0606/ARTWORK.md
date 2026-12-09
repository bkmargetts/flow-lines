# The Circle Arrives Late

*Triptych — three A3 sheets, four inks each, one seed.*

## Statement

Take a diamond-shaped board and cover it with dominoes chosen uniformly at
random from every possible tiling. A theorem (Jockusch–Propp–Shor, 1995)
says that as the board grows, something uncanny happens: the four corners
*freeze* into perfect brick courses, each corner owned by one of the four
ways a domino can sit, while the middle stays a molten jumble — and the
border between ice and liquid tends to an exact circle. The **arctic
circle**.

But only in the limit. On a small board there is no circle at all: just a
few frozen courses at the tips and a riot of coloured bars. This piece
shows the circle *arriving*. Three sheets, the same seed, the board growing
threefold each time — n = 16, 48, 144 — and each domino class given its own
ink: Prussian blue for the north ice, vermilion for the south, ochre for
the east, viridian for the west.

The pen width scales with the grain, about a third of the line pitch on
every sheet, so each panel puts down **the same amount of ink** (pen width
× line length ≈ 10.5–11 m·mm per sheet). Nothing about the material
changes from left to right; only the order does. Sheet I is a bold
De Stijl jumble of 120 thick marks. Sheet II is a woven field with the
circle starting to show at its edges. Sheet III, 9 500 fine strokes, sits
at the edge of resolution: from across the room the bars mix optically
into four soft colour fields around a shimmering disc, and up close every
one of them is still a single random domino.

Why it survived the cull: earlier runs tried the generator's
single-ink presets (the 'dissolve' iceberg, the brick outline, the upright
weave) and a single big four-ink diamond. They were handsome but static —
a picture *of* the theorem. The triptych is the theorem *happening*, and
sheet I alone holds up as a print you'd hang. The three sheets read as one
gesture from colour-chaos to order. No earlier concept used the Arctic
generator.

## Materials

| Item | Spec |
|---|---|
| Paper | 3 sheets Fabriano Artistico Hot Press 300 gsm, *Traditional White* (warm cream, ≈ #f1ead9), cut to A3 297 × 420 mm portrait |
| Sheet I pens | Posca PC-5M (1.8–2.5 mm bullet): Sunshine Yellow / ochre, Dark Green, Red, Dark Blue |
| Sheet II pens | Posca PC-3M (0.9–1.3 mm): the same four colours |
| Sheet III pens | Sakura Pigma Micron 02 (0.30 mm): Yellow, Green, Red, Blue — or any 0.3 mm pigment fineliner matched as closely as possible to the swatches |
| Target colours | ochre `#d9a21b` (east), viridian `#2f6b4f` (west), vermilion `#c8442c` (south), Prussian blue `#1d3b6e` (north) |
| Other | low-tack drafting tape, HB pencil, three identical 40 × 50 cm white float frames (or one long 3-window mount) |

Colour matching between the paint markers (I–II) and the fineliners (III) is
the one sourcing problem: swatch every candidate pen on an offcut of the
paper first, and choose the fineliner set to match the Posca set, not the
other way round. Sheet III's colours mix optically, so a slightly lighter
fineliner is fine; a different *hue* is not.

## Process

For each sheet, I → II → III:

1. Tape the A3 sheet portrait onto the plotter bed, square to the axes. All
   four layers of a sheet plot without moving the paper. The diamond is
   already placed in the SVG (245 mm wide, centred left-right, 18 mm above
   the vertical centre), so align the SVG's page to the paper's corners,
   with no extra margin or fit-to-page scaling.
2. Plot the four layer files in order, **lightest ink first**, swapping
   pens between passes:
   1. `sheet-<n>-1-yellow.svg` — ochre
   2. `sheet-<n>-2-green.svg` — viridian
   3. `sheet-<n>-3-red.svg` — vermilion
   4. `sheet-<n>-4-blue.svg` — Prussian blue
   Dominoes never overlap, so the inks never cross. Registration between
   passes matters, though, because the bars of different colours sit
   side by side on one lattice. Don't touch the tape until all four are done.
3. Posca (sheets I–II): prime each marker on scrap until it flows evenly,
   and let each layer dry for **10 minutes** before the next. Pen-down
   speed should be slow (≈ 25 mm/s) so the paint lays solid, and a short
   pen-down delay helps the bullet tip load. Shake the marker between layers.
4. Micron (sheet III): normal speed. This is ≈ 9 500 strokes and ≈ 36 m
   of line, a long job, so check the nib on scrap after each colour.
5. Let each sheet cure for 24 h. Then, in HB pencil, 15 mm below the bottom
   tip of the diamond, centred, write small: `n = 16 · 272 dominoes`,
   `n = 48 · 2 352 dominoes`, `n = 144 · 20 880 dominoes` (an Aztec
   diamond of order n holds n(n+1) dominoes). Bottom-right corner: `I/III`,
   `II/III`, `III/III`, signature, and `seed 11`.
6. Float-mount the three sheets in identical frames and hang them left to
   right, I → III, with 60–80 mm gaps and the diamonds' centres on one line.
   Sheet III should hang where people can step close to it.

## Plot settings

| Sheet | Order n | Pen | Line pitch | Strokes (Y/G/R/B) | Pen-down |
|---|---|---|---|---|---|
| I | 16 | 2.5 mm | 7.7 mm | 34 / 43 / 32 / 31 | ≈ 4.2 m |
| II | 48 | 0.9 mm | 2.6 mm | 253 / 281 / 281 / 296 | ≈ 12.2 m |
| III | 144 | 0.3 mm | 0.85 mm | 2355 / 2370 / 2372 / 2448 | ≈ 35.6 m |

- A3 portrait, 297 × 420 mm; diamond 245 × 245 mm, 26 mm side margins.
- SVG user units are 3 px/mm (viewBox 891 × 1260, `width="297mm"`).
- Strokes are reordered for travel (`orderPlot`), not chained, so every
  domino stays a separate, crisply capped mark.

## Reproduction

From the repo root, after `pnpm install && pnpm build`, save this as
`final.mjs` and run `node final.mjs concept-brainstorming/2026-12-09-0606`.
It writes all twelve SVGs byte-for-byte (core `generateArctic`,
`marks: 'all'`, seed 11, orders 16/48/144).

```js
// The Circle Arrives Late — reproduction script.
// Run from the repo root after `pnpm install && pnpm build`:
//   node final.mjs <outDir>
import { mkdirSync, writeFileSync } from 'node:fs';
import { join, resolve } from 'node:path';
const { generateArctic, toSVGLayers } = await import(resolve('packages/core/dist/index.js'));

const out = process.argv[2] ?? '.';
mkdirSync(out, { recursive: true });
const PX = 3;                 // core's BASE_PX_PER_MM
const W = 297, H = 420;       // A3 portrait, mm
const DIAMOND = 245;          // diamond width/height, mm
const LIFT = 18;              // diamond centre sits 18 mm above sheet centre
const SEED = 11;              // one seed for all three sheets
const SHEETS = [              // order n, pen width mm (≈ 1/3 of the line pitch)
  { roman: 'I',   order: 16,  pen: 2.5 },
  { roman: 'II',  order: 48,  pen: 0.9 },
  { roman: 'III', order: 144, pen: 0.3 },
];
// plot order: lightest ink first
const INKS = [
  ['domino-e', 'yellow', '#d9a21b'],
  ['domino-w', 'green',  '#2f6b4f'],
  ['domino-s', 'red',    '#c8442c'],
  ['domino-n', 'blue',   '#1d3b6e'],
];

for (const s of SHEETS) {
  const box = DIAMOND * PX;
  const r = generateArctic({ width: box, height: box, margin: 0, seed: SEED,
    order: s.order, marks: 'all', upright: false, wobble: 0.35 });
  const ox = (W * PX - box) / 2, oy = (H * PX - box) / 2 - LIFT * PX;
  const res = { width: W * PX, height: H * PX, seed: SEED,
    lines: r.lines.map((l) => ({ ...l, points: l.points.map((p) => ({ x: p.x + ox, y: p.y + oy })) })) };
  const layers = toSVGLayers(res, {
    strokeWidth: s.pen * PX, optimizePaths: false, precision: 2,
    layerColors: Object.fromEntries(INKS.map(([k, , hex]) => [k, hex])),
    physicalWidth: `${W}mm`, physicalHeight: `${H}mm`,
  });
  INKS.forEach(([k, name], i) => {
    const l = layers.find((x) => x.layer === k);
    const file = `sheet-${s.roman}-n${s.order}-${i + 1}-${name}.svg`;
    writeFileSync(join(out, file), l.svg);
    const n = res.lines.filter((x) => x.layer === k);
    const mm = n.reduce((a, x) => a + x.points.slice(1).reduce((b, p, j) => b + Math.hypot(p.x - x.points[j].x, p.y - x.points[j].y), 0), 0) / PX;
    console.log(file, n.length, 'strokes', (mm / 1000).toFixed(1), 'm');
  });
}
```

`preview.png` was made by concatenating each sheet's four layer bodies
into one SVG on a `#f1ead9` background, rasterizing with
`node scripts/svg-to-png.mjs <sheet>.svg <sheet>.png --width 1200 --background '#f1ead9'`,
and placing the three PNGs side by side on a grey wall. At that size
sheet III's 0.3 mm lines blend into pale fields. That's roughly what it
looks like from across the room, but on paper the colours are full strength.

## Wishes

- An `arctic` CLI command with `--split-layers`. Today the generator
  is reachable only from core or the web module, so a four-ink plot needs
  a scratch script.
- A `fill` / `box` placement option on `generateArctic` (diamond size and
  offset in page units). The script re-centres the lines by hand to get a
  fixed physical diamond on every sheet.
- Spine length control. A spine slightly shorter than the domino would
  leave a hairline of paper between welded neighbours in the liquid region
  without breaking the frozen rules, and that could read beautifully at
  small n.
