# Two Winters

*Two-colour pen plot, A3. Plate drawn from two uniformly random domino tilings of the Aztec diamond AD(200).*

## Statement

Nobody drew the circle.

Each colour on this sheet is a single, exactly uniform random tiling of a
diamond by 40,200 dominoes. The Prussian-blue pass inks only the *horizontal*
dominoes of one tiling; the vermilion pass inks only the *vertical* dominoes of
a second, completely unrelated tiling. Neither program, nor either seed, knows
the other exists.

And yet both of them freeze. The arctic circle theorem says a random tiling of
this shape locks into rigid brickwork near its four corners and stays molten
inside the inscribed circle — so the blue winter freezes solid at the top and
bottom poles, the red winter at the left and right, and both melt in exactly
the same place. Where the two melts overlap the sheet becomes a three-tone
weave: blue alone, red alone, tiny dark crosses where both chose to ink a cell,
and leads of bare paper where neither did — open water threading through pack
ice. The edge of that disc is the only circle on the page, and it is drawn by
agreement between two accidents.

Why this one survived: a single tiling inked in two colours (tried first) is a
perfect mosaic — every cell is covered exactly once, so the interior goes flat
and the circle disappears into even tone. Ink only one class and you get a
lovely dissolve, but it's an illustration of the theorem, not a picture. Two
independent tilings are what give the interior its paper — and it's the paper,
not the ink, that carries the light. At arm's length it is a cool, quiet
geometric plate (a diamond, a disc, two colours quartering it like a
heraldic field); up close it is pure noise. That double reading is what I'd
want on a wall.

Discarded along the way: the four presets as-is (`dissolve`, `horizon`,
`brick`, `weave`), four-colour per-class plots (garish, tartan-like), an
"agreement" variant with the *same* classes from two seeds (the overprinted
caps went to mud and swallowed the circle), the upright/square rotation
(loses the diamond's tension), orders 80–160 (circle too soft and lumpy at A3),
and black+red / indigo+sepia palettes (the blue–vermilion pair is the only one
where the crosses read as a third colour).

## Materials

- **Paper:** Somerset Satin, Soft White (warm off-white, ≈ `#f2ecdf`), 300 gsm,
  cut to **A3 portrait (297 × 420 mm)**. Any smooth hot-pressed cotton in a warm
  white works; avoid cold-press — the 0.6 mm line pitch needs a smooth surface.
- **Pen 1 — Vermilion** `#d4502f`: 0.25–0.3 mm technical pen (e.g. Rotring
  Isograph 0.25) charged with a pigmented vermilion drawing ink (e.g. Winsor &
  Newton Drawing Ink *Vermilion*), or a 0.3 mm pigment fineliner in a warm
  orange-red.
- **Pen 2 — Prussian blue** `#1d3f7a`: same pen size, pigmented Prussian/deep
  blue drawing ink (or a 0.3 mm pigment fineliner in deep blue).
- Low-tack drafting tape; a soft graphite pencil (HB) for the inscription.
- Presentation: float-mounted in a white box frame with 40 mm of reveal; no
  window mat (the diamond needs the whole sheet's air around it).

## Process

1. Tape the sheet to the plotter bed by its corners, portrait, origin at the
   sheet's top-left corner. **Do not move the sheet until both passes are done**
   — registration between the passes comes entirely from leaving it taped.
2. Load the **vermilion** pen. Plot `artwork-layer-1-vermilion.svg` at 100 %
   scale (the file is 297 × 420 mm; the diamond is 237 mm corner-to-corner,
   30 mm from each side edge, lifted 12 mm above true centre).
   Pen-down speed slow-ish (≈ 25 mm/s for liquid ink) so the long cap rules
   don't skip. Re-prime the pen if a rule starts dry; the left/right caps are
   ≈ 400 long vertical rules each.
3. Let the vermilion dry fully — **at least 30 minutes** for drawing ink
   (15 for pigment fineliner). The blue pass crosses red lines thousands of
   times in the disc; wet ink there will drag pink into the blue.
4. Swap to the **Prussian-blue** pen without touching the sheet. Plot
   `artwork-layer-2-prussian.svg`. Blue goes second because it's the darker,
   more opaque ink — its crossings sit on top of the red and give the small
   near-black "+" marks that read as the third tone.
5. Dry flat for an hour. Untape.
6. In pencil, 12 mm below the diamond's bottom point, centred, very light:
   `AD(200) · 1204 / 2026`. Sign and edition bottom-right of the sheet margin.
7. Float-mount.

## Plot settings

| | |
|---|---|
| Sheet | A3 portrait, 297 × 420 mm (SVG units: 4 px = 1 mm, viewBox 1188 × 1680) |
| Image | Diamond 237 × 237 mm (side margin 30 mm, top margin ≈ 79.5 mm, bottom ≈ 103.5 mm) |
| Pens | 2 passes, 0.25–0.3 mm, one colour each |
| Line pitch | ≈ 0.59 mm (one lattice cell at order 200) |
| Strokes | vermilion 9,169 · blue 9,441 (already plot-ordered by the generator) |
| Ink length | ≈ 23.3 m vermilion · ≈ 24.3 m blue (pen-down) |

## Reproduction

Generated with the core `generateArctic` generator (no CLI command exists for
it). From the repo root, after `pnpm install && pnpm build`, save the script
below as `two-winters.mjs` anywhere and run:

```sh
node two-winters.mjs concept-brainstorming/2026-12-04-0606 1204 2026
```

It writes both SVGs byte-for-byte (sha256 `31bd742f…a5e` vermilion,
`402089c1…137` blue).

```js
// Two Winters — reproduction script. Run from the repo root after `pnpm build`:
//   node final.mjs <outDir> [seedBlue] [seedRed]
import { writeFileSync, mkdirSync } from 'node:fs';
import { resolve } from 'node:path';
const { generateArctic, toSVG } = await import(resolve('packages/core/dist/index.js'));

const outDir = process.argv[2] ?? '.';
const SEED_BLUE = Number(process.argv[3] ?? 1204);
const SEED_RED = Number(process.argv[4] ?? 2026);
const PX_PER_MM = 4;
const PAGE_W = 297, PAGE_H = 420;          // A3 portrait, mm
const SIDE_MARGIN = 30;                     // diamond is 237 mm corner-to-corner
const LIFT = 12;                            // optical centre: diamond sits 12 mm above true centre
const ORDER = 200;

const W = PAGE_W * PX_PER_MM, H = PAGE_H * PX_PER_MM;
mkdirSync(outDir, { recursive: true });

// Each pass is a full uniformly random tiling (marks: 'all'); we keep only one
// orientation per pass. Generating 'all' fixes the fit to the whole diamond, so
// both passes land on the identical lattice regardless of seed.
function pass(seed, classes) {
  const r = generateArctic({
    width: W, height: H - 2 * LIFT * PX_PER_MM, margin: SIDE_MARGIN * PX_PER_MM,
    seed, order: ORDER, marks: 'all', upright: false, wobble: 0.4,
  });
  const keep = new Set(classes.map((c) => `domino-${c}`));
  return { ...r, height: H, lines: r.lines.filter((l) => keep.has(l.layer)) };
}

const blue = pass(SEED_BLUE, ['n', 's']);   // horizontal dominoes of winter one
const red = pass(SEED_RED, ['e', 'w']);     // vertical dominoes of winter two
const opts = { strokeWidth: 1.2, physicalWidth: `${PAGE_W}mm`, physicalHeight: `${PAGE_H}mm` };
writeFileSync(`${outDir}/artwork-layer-1-vermilion.svg`, toSVG(red, opts));
writeFileSync(`${outDir}/artwork-layer-2-prussian.svg`, toSVG(blue, opts));
console.log(`blue ${blue.lines.length} strokes, red ${red.lines.length} strokes`);
```

The preview was produced by merging the two layer SVGs into one document
(each layer recoloured and wrapped in a `mix-blend-mode:multiply` group over a
`#f2ecdf` sheet rect) and rasterizing with
`node scripts/svg-to-png.mjs preview.svg preview.png --width 2400 --background '#f2ecdf'`.

## Wishes

- An `arctic` CLI command with `--classes n,s` (ink an arbitrary subset of
  domino classes) and a fixed whole-diamond fit, so two-seed overprints like
  this don't need a scratch script that generates `marks: 'all'` and filters
  by layer.
- A `--split-layers`-style preview in `svg-to-png.mjs` that composites several
  layer SVGs with multiply blending and per-layer inks.
