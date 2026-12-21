# Four Winds

*Four films, one random tiling. Aztec diamond of order 90 — 8,190 dominoes —
split by compass class and hung as a stack in a shadow box.*

![preview](preview.png)

## Statement

A domino tiling of the Aztec diamond is sampled exactly uniformly at random
(domino shuffling, seed 2112). Every domino falls into one of four classes,
which mathematicians name **north, south, east and west**. The arctic circle
theorem says that, at this size, each class freezes into perfect brick
courses in *its own* corner — the north dominoes really do congregate in
the north — while inside an inscribed circle all four tumble together in
disorder. Nobody wrote a circle into the algorithm; it is what pure
chance looks like when it is constrained at the boundary.

The piece takes the names literally. Each class is plotted on its own sheet
of clear film in its own ink — black north, teal east, vermilion south,
white west — and the four films hang a few millimetres apart in a deep
frame over a warm stone board. Head-on they lock together into a single
tiling: four calm, ruled corners around a woven, kilim-like disc. Step to
the side and the disc comes apart into four drifting weather systems, each
colour's dashes casting shadows on the films beneath. The frozen corners
stay aligned at their edges; only the chaos moves.

Why it survived the cull: the single-class "dissolve" render (a solid cap
dripping into speckle) was elegant but a diagram; the four-colour single
sheet looked like a textile but was only a print. Splitting the classes
across physical layers is the one version where the material *is* the
mathematics — the four classes are genuinely independent drawings that only
become a tiling when you stand in the right place. Order 90 was chosen over
72 (too coarse, circle mushy) and 110 (the 0.7 mm acrylic nib clogs the
liquid region to mud).

## Materials

- **Films (×4):** Grafix Dura-Lar *Clear* 0.005" (0.13 mm) polyester film,
  cut 297 × 297 mm from A3 sheets. Plus one spare sheet for test strips.
- **Pens:** Uni Posca PC-1MR (0.7 mm extra-fine pin tip), water-based
  acrylic paint marker, one per layer:
  | Layer | Class | Posca colour | Preview hex |
  |---|---|---|---|
  | 1 (back) | north | Black (24) | `#141414` |
  | 2 | east | Molotow ONE4ALL 127HS-EF *Petrol* (see note) | `#1f6f78` |
  | 3 | south | Red (15) | `#c8361f` |
  | 4 (front) | west | White (1) | `#f4f1e8` |

  Note on teal: Posca's extra-fine range has no deep teal, so layer 2 uses
  Molotow ONE4ALL acrylic (1 mm extra-fine nib) in *Petrol*; accept the
  slightly heavier line, it sits second from the back. Fallback: Posca
  PC-1MR Dark Green.
- **Backboard:** 2 mm mount board in a warm stone grey, e.g. G.F Smith
  Colorplan *Stone* or any board near `#b4ab9c` — mid-tone is essential so
  both the black and the white layers read.
- **Frame:** deep shadow-box frame, internal rebate ≥ 30 mm, ~380 × 380 mm
  external, museum glass or acrylic front.
- **Spacers:** clear acrylic frame spacers, 5 mm (×3 sets) and 10 mm (×1 set
  between backboard and layer 1).
- Isopropyl alcohol 70 %+, lint-free cloth, cotton gloves, low-tack drafting
  tape, 4 mm hole punch or archival clear corner mounts.

## Process

1. **Prepare film.** Wearing gloves, wipe each film with isopropyl alcohol
   and let it flash off (2 min). Fingerprints repel acrylic marker.
2. **Test strip.** On the spare film, plot the first ~100 strokes of
   layer 3 (vermilion). If the paint beads or skips, slow the plotter to
   ≤ 25 mm/s pen-down and re-prime the Posca. Proceed only when lines are
   solid end to end.
3. **Register.** Tape each film to the bed in the same corner jig (an
   L-square taped to the bed at the plot origin). All four SVGs share an
   identical 297 × 297 mm page and identical coordinates, so registration
   is purely the jig — no marks are printed on the film.
4. **Plot layer 1** `artwork-layer-1-north-black.svg` — Posca Black.
5. **Plot layer 2** `artwork-layer-2-east-teal.svg` — teal/petrol.
6. **Plot layer 3** `artwork-layer-3-south-vermilion.svg` — Posca Red.
7. **Plot layer 4** `artwork-layer-4-west-white.svg` — Posca White. Shake
   the white well; re-prime every ~300 strokes (white settles fastest).
   Each layer is its own sheet, so there is no wet-on-wet risk — but let
   every film dry flat **at least 1 hour** before handling, 24 h before
   framing (acrylic stays soft and will print onto the next film).
8. **Assemble, back to front:** backboard → 10 mm spacer → film 1 (black,
   north) → 5 mm → film 2 (teal, east) → 5 mm → film 3 (vermilion, south)
   → 5 mm → film 4 (white, west) → glass. Painted side of every film faces
   the viewer. Align the four diamonds' corners by eye over a lightbox
   before closing — square the north tip of each film to a pencil tick on
   the backboard.
9. **Hang** at eye height with a raking side light (window or a spot at
   ~30°) so each film's strokes cast a faint shadow on the ones behind.

## Plot settings

- Page: 297 × 297 mm square (fits A3), orientation n/a, 15 mm margin;
  the diamond spans 267 mm tip to tip.
- Pens: 0.7 mm Posca PC-1MR on layers 1, 3, 4; ~1 mm Molotow EF on layer 2. SVGs and previews are drawn at 0.7 mm.
- Strokes: 973 / 923 / 990 / 957; pen-down ink ≈ 6.4 / 5.8 / 6.4 / 5.8 m.
  Strokes are reordered (`orderPlot`), never chained, so each domino run
  stays a crisp, separately capped rule.
- Speed: ≤ 25 mm/s pen-down for acrylic on film.

## Reproduction

From the repo root after `pnpm install && pnpm build`:

```sh
node four-winds.mjs concept-brainstorming/2026-12-21-0609
```

with `four-winds.mjs` as below (seed **2112**, order **90**, all four
classes from one tiling, split by layer — byte-identical on re-run):

```js
// Four Winds — one uniformly random domino tiling of the Aztec diamond AD(90),
// split by domino class onto four films. Run from the repo root after `pnpm build`:
//   node four-winds.mjs concept-brainstorming/2026-12-21-0609
import { writeFileSync } from 'node:fs';
import { join } from 'node:path';
const { generateArctic, toSVG } = await import(join(process.cwd(), 'packages/core/dist/index.js'));

const out = process.argv[2];
const PX = 3;                 // BASE_PX_PER_MM
const SIDE = 297;             // 297 × 297 mm square, cut from A3 film
const r = generateArctic({
  width: SIDE * PX, height: SIDE * PX, margin: 15 * PX,
  seed: 2112, order: 90, marks: 'all', upright: false, wobble: 0.35,
});
const FILMS = [               // bottom → top in the frame
  ['n', 'north-black', '#141414'],
  ['e', 'east-teal', '#1f6f78'],
  ['s', 'south-vermilion', '#c8361f'],
  ['w', 'west-white', '#f4f1e8'],
];
FILMS.forEach(([cls, name, ink], i) => {
  const lines = r.lines.filter((l) => l.layer === `domino-${cls}`);
  const svg = toSVG({ ...r, lines }, {
    strokeColor: ink, strokeWidth: 0.7 * PX,
    physicalWidth: `${SIDE}mm`, physicalHeight: `${SIDE}mm`,
  });
  writeFileSync(join(out, `artwork-layer-${i + 1}-${name}.svg`), svg);
  console.log(name, lines.length, 'strokes');
});
```

The previews (`preview.png` head-on, `preview-parallax.png` simulating a
viewer standing to the left — each film offset 9/5 px further with a soft
shadow) were made by rasterising each SVG with
`node scripts/svg-to-png.mjs <layer>.svg <mask>.png --width 1600 --background '#ffffff' --stroke '#000000'`
and compositing the inverted masks in the ink colours above over `#b4ab9c`
(PIL), bottom layer first.

## Wishes

- A `flow-lines arctic` CLI command with `--split-layers`, so this whole
  piece is one seeded command instead of a script.
- A transparent-background option for `svg-to-png.mjs` (layer alpha masks
  for compositing multi-film previews without the invert step).
- Per-class line *styles* in the arctic generator (e.g. double rules for
  one class) for single-ink versions of the four-winds idea.
