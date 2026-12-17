# Carta Azzurra

*Two-pen chiaroscuro on blue-grey paper, A3 portrait. One drawing, one sheet.*

## Statement

Venetian draughtsmen drew on *carta azzurra*, blue paper: black chalk for
shadow, white for light, and the bare sheet for every tone between. This
piece uses that method on a subject with no light in it at all.

It is one tiling of the Aztec diamond, order 260: 67,860 dominoes chosen
exactly uniformly at random by domino shuffling. Every domino belongs to
one of four classes. The **north** class is drawn in white, the
**south** class in black, and east and west are not drawn, so they show
as the paper. Nothing in the code shades anything. Even so, the sheet
shows a lit sphere sitting in a diamond: a frozen cap of white light at
the top, a frozen cap of shadow at the bottom, and between them a
shimmering disc where light and dark interleave around the paper's own
mid-tone. Its rim is the *arctic circle*. Jockusch–Propp–Shor proved that
this boundary appears, razor-sharp, in almost every large random tiling,
and here it plays the part a terminator plays on a moon.

**Why this one survived the cull.** The Arctic generator is new, and no
earlier studio piece uses it. I rendered its four presets, a
two-seed "consensus" overprint, adjacent-class and vertical-class
splits, upright and diamond orientations, and orders from 110 to 260.
On cream paper, every one-ink version read as a diagram of the theorem.
The change came from moving to toned paper and giving the two opposite
poles two opposite inks. The tone then stops reading as density and
starts reading as *light*, and the drawing becomes a sculpted object.
I flipped the first version so the white sits on top: light from above
is the convention every eye trusts, and it turns the shape from a
teardrop into a pearl. Seed 1217 has a soft, slightly irregular crown on
the arctic boundary, which looks like a hand-drawn terminator rather than
a compass arc.

## Materials

- **Paper:** A3 (297 × 420 mm), 160 gsm mid blue-grey pastel/drawing
  paper with a light tooth, close to **#6F8296**. For example, Fabriano
  Tiziano in a blue-grey ("Avio") or Canson Mi-Teintes in a steel/sky
  blue-grey. Avoid heavy laid texture: the lines are 0.5 mm apart.
- **Pen 1 (light):** white gel pen, ~0.3–0.4 mm line, e.g. Sakura Gelly
  Roll 08 White. Ink ≈ **#F3F0E6**.
- **Pen 2 (shadow):** black pigment fineliner 0.3 mm, e.g. Sakura Pigma
  Micron 03 Black, or a blue-black if you want it softer. Ink ≈
  **#1C2230**.
- Low-tack masking tape; a sheet of glassine for interleaving; a float
  mount in a pale grey or natural oak frame with ≥ 50 mm of air around
  the diamond.

## Process

1. Tape the A3 sheet to the plotter bed at all four corners, portrait.
   The sheet must **not move** between passes: both layers come from the
   same tiling and share endpoints along the arctic boundary.
2. Test the white gel pen on an offcut of the same paper. Gel skips on
   toothy stock at speed, so plot it slowly (≈ 50–60% of your usual pen-down
   speed).
3. **Pass 1:** plot `artwork-layer-1-white.svg` with the white gel pen.
   This is the light (north-class spines: the top cap and the white
   speckle of the disc).
4. Leave the sheet taped in place and let the gel dry **at least 30 min**.
   The black pen crosses wet gel nowhere (the classes never share a
   domino), but the pen carriage passes over it.
5. **Pass 2:** plot `artwork-layer-2-black.svg` with the 0.3 mm black
   fineliner. This is the shadow (south-class spines: the bottom cap and
   the dark speckle).
6. Do not add a third pen. East and west are left undrawn on purpose: the
   paper is the third crayon.
7. Check the frozen caps for gel skips. Re-plot **only** the white layer
   if more than a few lines are broken; it retraces cleanly.
8. Sign in graphite, bottom right, below the diamond's tip. Float-mount
   and frame behind glass, under glassine until then.

## Plot settings

- Paper A3, portrait, 22 mm margin (the diamond is fitted inside it and
  centred, ≈ 253 × 376 mm overall).
- Both pens 0.3 mm nominal; one lattice unit ≈ 0.53 mm, so the frozen
  caps are near-solid rules.
- Each layer: ~7,800 strokes, ≈ 24 m pen-down and ≈ 24 m pen-up travel.
  The strokes are short dashes, so pen-lift count dominates the plot time:
  budget a few hours per pass.
- `artwork.svg` is the combined two-colour preview/reference; plot the
  two layer files, not this one.

## Reproduction

The files in this folder are byte-identical from:

```sh
pnpm install && pnpm build
node carta.mjs concept-brainstorming/2026-12-17-0606
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-17-0606/artwork.svg \
  concept-brainstorming/2026-12-17-0606/preview.png --width 1600 --background '#6f8296'
```

```js
// carta.mjs — "Carta Azzurra": one exactly-uniform random domino tiling of the
// Aztec diamond AD(260), split by domino class into two pens for toned paper.
// N-class spines -> white gel (light), S-class spines -> black pigment (shadow);
// E/W classes are never drawn, so the paper's own blue-grey is the middle tone.
// Run from the repo root after `pnpm build`.
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const core = await import(join(process.cwd(), 'packages', 'core', 'dist', 'index.js'));
const { generateArctic, toSVG, getPaperSize, pageMetrics, BASE_PX_PER_MM, measurePenTravel } = core;
const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });

const m = pageMetrics(getPaperSize('a3'), 'portrait', BASE_PX_PER_MM); // 297 x 420 mm
const W = m.widthPx, H = m.heightPx;
const SEED = 1217;
const res = generateArctic({
  width: W, height: H,
  margin: 22 * m.pxPerMm,
  seed: SEED,
  preset: 'horizon',   // inks the N and S classes
  order: 260,          // the generator's maximum: 67,860 dominoes
});

const page = { physicalWidth: '297mm', physicalHeight: '420mm', strokeWidth: 0.3 * m.pxPerMm };
const LIGHT = '#f3f0e6', DARK = '#1c2230';
const pick = (layer) => ({ ...res, lines: res.lines.filter((l) => l.layer === layer) });
const light = pick('domino-n');
const dark = pick('domino-s');

writeFileSync(join(outDir, 'artwork-layer-1-white.svg'), toSVG(light, { ...page, strokeColor: LIGHT }));
writeFileSync(join(outDir, 'artwork-layer-2-black.svg'), toSVG(dark, { ...page, strokeColor: DARK }));
writeFileSync(join(outDir, 'artwork.svg'), toSVG(res, { ...page, layerColors: { 'domino-n': LIGHT, 'domino-s': DARK } }));

for (const [name, r] of [['white', light], ['black', dark]]) {
  const t = measurePenTravel ? measurePenTravel(r) : null;
  const draw = r.lines.reduce((s, l) => s + l.points.slice(1).reduce((a, p, i) => a + Math.hypot(p.x - l.points[i].x, p.y - l.points[i].y), 0), 0);
  console.log(name, 'strokes', r.lines.length, 'draw m', (draw / m.pxPerMm / 1000).toFixed(1), 'travel', JSON.stringify(t));
}
```

`carta.mjs` runs from the repo root. Seed **1217**, preset `horizon`,
order **260**. The SHA-256 prefixes it produced at the time of
writing were `82d1a96b…` (white), `e4f0ab4a…` (black), and `139c3978…`
(combined).

## Wishes

- An Arctic CLI command with `--split-layers`, so this piece is one
  command rather than a script.
- A per-class mark choice (e.g. spines for N/S but outlines for E/W), to
  let the paper-tone zone carry a third, faint texture in a mid-grey pen.
- A gel-pen-friendly plot mode: slower pen-down, plus a dwell on
  pen-down for inks that need a moment to start flowing.
