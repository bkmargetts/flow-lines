# Thaw

![preview](preview.png)

## Artist statement

A single drop of water hangs on an empty sheet. Its tip is frozen: tight,
level rules packed into a perfect wedge of ice. Partway down, the rules
crack along a jagged line and break into short dashes, and the dashes
loosen and thin out across the round belly of the drop until the last few
fall off the bottom. Then the paper is washed with clean water, and the
liquid half really does melt. The blue dashes bleed and soften into a
pale bloom, while the ice above, drawn in waterproof pigment, stays sharp.

Nothing in the drawing was shaped to look like a drop. It is one
uniformly random domino tiling of an Aztec diamond of order 160 (25,760
dominoes), drawn with the repo's new `arctic` generator. Only the
north-facing class of domino is inked. The *arctic circle theorem* says
that such a tiling freezes into perfect brickwork outside the inscribed
circle and stays disordered inside it, with a boundary that sharpens as
the diamond grows. With one class inked, the diamond's top corner is the
frozen region, which welds into solid rules, and the circle is the
liquid. Together they make a teardrop. The mathematicians who proved it
called the boundary the arctic circle because of the frozen corners. This
piece takes the name at its word: what the theorem calls frozen is
plotted in ice, and what it calls liquid is plotted in an ink that water
dissolves.

I cut a lot before this one. I tried four-ink tartans of all four domino
classes, which looked lovely as textiles but read as an even grey at
arm's length. The 45° "upright" weave lost the circle completely. A
didactic chart of six diamonds at doubling orders showed the law emerging
but had a dead top row and repeated the growth-chart format of an earlier
piece. A two-pole blue/vermilion lens came closest. The lone drop won
because it is the one image that needs no caption: a passer-by sees ice
melting, and only the plate's title tells them the melting line is a
theorem. The split into two inks isn't an aesthetic overlay either. The
plotting script sorts strokes by how far the tiling welded them, so the
chemistry of the wash separates exactly what the combinatorics separated.
A few long welded runs strand inside the liquid region. In permanent ink
they survive the wash as dark floes in the melt, and they're my favourite
detail in the piece.

## Materials

- **Paper** — Arches Aquarelle **Hot Press**, 300 gsm (140 lb), natural
  white (hex ref `#f7f3ea`), cut to **A3 portrait, 297 × 420 mm**. It has
  to be hot-press so the 0.3 mm rules stay crisp and the sheet survives a
  wet wash without cockling. Fabriano Artistico Extra White HP 300 gsm is
  an acceptable substitute.
- **Pen 1 — "ice"**: Sakura **Pigma Micron 03 (0.35 mm), Blue** — archival,
  waterproof pigment ink. Plotted colour ≈ `#1c2a5c` (deep navy). It **must
  be a waterproof pigment pen**, because the whole piece depends on it
  surviving the wash. Faber-Castell Pitt Artist Pen S, 141 *Delft Blue*, is
  the alternative.
- **Pen 2 — "melt"**: **STABILO point 88 fineliner (0.4 mm), 88/41 Blue** —
  water-based, re-wets and bleeds readily. Plotted colour ≈ `#2a6fb0`.
  This one **must be water-soluble**. Test it before committing the sheet
  (see step 1).
- **Wash**: clean, cold distilled water. A soft 25 mm (1") flat
  synthetic wash brush and a No. 6 round.
- **Board and tape**: a rigid board (gator board or 5 mm foamboard) slightly
  larger than A3, and 25 mm low-tack artist's tape or gummed paper tape.
- **Pencil**: HB graphite for the title and signature.

## Process

1. **Test strip (do not skip).** On an offcut of the same paper, draw a few
   strokes with each pen, wait 30 min, then brush water across both. The
   Micron strokes must not move at all. The STABILO strokes should feather
   into a soft halo about 1 mm wide. If the STABILO barely moves, plan a
   second wet pass in step 7. If it floods (more than 3 mm), use less water
   on the brush.
2. **Mount.** Tape the A3 sheet to the board on all four edges, with
   ~8 mm of tape on the paper. Keep it taped until the very end. The tape
   holds registration between the two pen passes and keeps the sheet flat
   during the wash. Put the board on the plotter bed and set the origin at
   the paper's top-left corner, since both SVGs share one 297 × 420 mm page.
3. **Plot `artwork-layer-1-ice.svg`** with the Micron 03 Blue. That's 209
   strokes, about 4.3 m of ink. Plot it first so the dense frozen wedge is
   never ridden over by the other pen. Allow **30 min** to dry.
4. **Plot `artwork-layer-2-melt.svg`** with the STABILO 88/41 without
   moving the board. That's 2,768 short dashes, about 7.3 m of ink and
   about 8 m of pen-up travel. Use a modest pen-down speed so the fibre tip
   doesn't skip on the short marks. Let it dry for **1 hour**.
5. **Look before you wet.** You now have the "frozen" state: a navy wedge
   that cracks into blue dashes. (You can stop here for an unwashed
   *proof* impression, labelled as such.)
6. **The thaw.** Lay the board flat. Load the flat brush with water and
   blot it once on a tissue. Starting at the **bottom** of the drop,
   draw single horizontal strokes across the dashes, following their
   direction. Work upwards row by row, one pass per row and no scrubbing.
   **Stop about 5 mm below the jagged crack line** where the wedge breaks
   up. The water must never touch the solid wedge, because the line
   between washed and unwashed is supposed to sit just under the arctic
   circle. The floes (navy dashes inside the bulb) can be washed over
   freely since they are waterproof.
7. **Bloom.** While the paper is still damp, touch a few single drops of
   water from the round brush onto the lowest, sparsest dashes at the
   bottom of the drop, and let them spread on their own. Do this in 3 to
   5 places and no more. If the test strip in step 1 showed little
   bleed, now repeat step 6 once over the lower half only.
8. **Dry flat, still taped, for 24 h.** Then peel the tape slowly away
   from the image at a low angle.
9. **Finish.** In HB pencil, write *Thaw* centred about 30 mm below the
   lowest mark. Below it, smaller, add *AD(160) · seed 11*. Sign and
   number at the lower right. Present it float-mounted in a white box frame
   with a 30 mm reveal, so the deckle-free cut edge and the slight surface
   texture of the wash are visible.

## Plot settings

| | |
|---|---|
| Paper | A3, 297 × 420 mm, portrait |
| Image | 240 × 240 mm diamond bounding box, centred horizontally (28.5 mm side margins), top at 70 mm. The drop sits high, with ~110 mm of empty paper below it, so it hangs |
| Layer 1 — ice | Pigma Micron 03 Blue, 209 paths, ~4.3 m ink, ~1.8 m travel |
| Layer 2 — melt | STABILO point 88/41 Blue, 2,768 paths, ~7.3 m ink, ~8.0 m travel |
| Spacing | lattice pitch 0.75 mm (rules 0.75 mm apart in the frozen wedge) |
| SVG units | viewBox 1188 × 1680 = 4 px/mm, physical size tagged in mm |

## Reproduction

There's no `arctic` CLI command, so the SVGs come from a scratch script
that calls the core generator directly. From the repo root, after
`pnpm install && pnpm build`, save this as `thaw.mjs` (anywhere) and run
`node thaw.mjs concept-brainstorming/2026-12-07-0611`. It regenerates both
SVGs **byte-for-byte** (sha256 `00a6a65b…` for the ice layer and
`50490dad…` for the melt layer).

```js
// Thaw — one arctic-circle tiling split into two pen layers by weld length.
// usage: node thaw.mjs <outDir>   (run from the repo root after `pnpm build`)
import { writeFileSync } from 'node:fs';
import { resolve } from 'node:path';
const { generateArctic, toSVG } = await import(resolve('packages/core/dist/index.js'));
const out = process.argv[2] ?? '.';
const SEED = 11, ORDER = 160, SIZE_MM = 240, TOP_MM = 70, ICE_MIN_DOMINOES = 5;
const K = 4, Wmm = 297, Hmm = 420, W = Wmm * K, H = Hmm * K; // 4 px per mm
const x0 = (Wmm - SIZE_MM) / 2;
const res = generateArctic({ width: SIZE_MM * K, height: SIZE_MM * K, margin: 0,
  seed: SEED, order: ORDER, marks: 'one', wobble: 0.5 });
const unit = (SIZE_MM * K) / (2 * ORDER);       // one lattice unit; a domino is 2
const half = (SIZE_MM * K) / 2;
const len = (l) => l.points.reduce((s, p, i) => i ? s + Math.hypot(p.x - l.points[i-1].x, p.y - l.points[i-1].y) : 0, 0);
const ice = [], melt = [];
for (const l of res.lines) {
  const L = len(l);
  const yMid = l.points.reduce((a, p) => a + p.y, 0) / l.points.length;
  const chord = 2 * Math.max(0, half - Math.abs(yMid - half)); // diamond width at this height
  // ice = welded rules: >= 5 dominoes long, or spanning the whole chord (the frozen tip's short rows)
  const isIce = L / (2 * unit) >= ICE_MIN_DOMINOES || L >= 0.85 * chord - 2 * unit;
  const moved = { ...l, layer: isIce ? 'ice' : 'melt',
    points: l.points.map((p) => ({ x: p.x + x0 * K, y: p.y + TOP_MM * K })) };
  (isIce ? ice : melt).push(moved);
}
const o = { strokeWidth: 0.3 * K, physicalWidth: `${Wmm}mm`, physicalHeight: `${Hmm}mm` };
writeFileSync(`${out}/artwork-layer-1-ice.svg`, toSVG({ lines: ice, width: W, height: H, seed: SEED }, { ...o, strokeColor: '#1c2a5c' }));
writeFileSync(`${out}/artwork-layer-2-melt.svg`, toSVG({ lines: melt, width: W, height: H, seed: SEED }, { ...o, strokeColor: '#2a6fb0' }));
console.log(`ice ${ice.length} strokes, melt ${melt.length} strokes`);
```

**Preview.** Each layer is rasterized in black with `scripts/svg-to-png.mjs`.
A short Python/PIL script then composites them on paper colour and
simulates the wash. The melt layer is blurred slightly for the bleed and
heavily for the pooled bloom, and the ice layer stays crisp:

```sh
node scripts/svg-to-png.mjs $DIR/artwork-layer-1-ice.svg  ice.png  --width 2000 --background '#ffffff' --stroke '#000000'
node scripts/svg-to-png.mjs $DIR/artwork-layer-2-melt.svg melt.png --width 2000 --background '#ffffff' --stroke '#000000'
python3 preview.py . $DIR/preview.png
```

```python
# Thaw preview: composite the two svg-to-png layer rasters with a simulated wash.
import sys
import numpy as np
from PIL import Image, ImageFilter
d, out = sys.argv[1], sys.argv[2]
ice = np.asarray(Image.open(d + '/ice.png').convert('L'), float) / 255
melt_im = Image.open(d + '/melt.png').convert('L')
melt = np.asarray(melt_im, float) / 255
bleed = np.asarray(melt_im.filter(ImageFilter.GaussianBlur(2.2)), float) / 255
wash = np.asarray(melt_im.filter(ImageFilter.GaussianBlur(28)), float) / 255
paper = np.array([247, 243, 234], float)
melt_ink = np.array([42, 111, 176], float)
ice_ink = np.array([28, 42, 92], float)
img = paper * np.ones(ice.shape + (3,))
def lay(img, cov, col):
    cov = np.clip(cov, 0, 1)[..., None]
    return img * (1 - cov) + img * col / 255 * cov
img = lay(img, np.clip((1 - wash) * 1.4, 0, 1) * 0.35, melt_ink)    # the wash pooling
img = lay(img, 0.55 * (1 - bleed) + 0.35 * (1 - melt), melt_ink)    # dashes, softened
img = lay(img, (1 - ice) * 0.95, ice_ink)                          # permanent ice, crisp
Image.fromarray(img.clip(0, 255).astype('uint8')).save(out, optimize=True)
```

The preview is only an approximation. Real STABILO bleed is uneven and
wetter in the lower rows, and that unevenness is the point of doing the
wash by hand.

## Wishes

- **An `arctic` CLI command.** Every other generator of this weight has
  one. Reaching it meant a scratch script, and a `--split-layers` there
  would give the per-class pens for free.
- **A frozen/liquid split in the generator itself.** The weld step in
  `marks.ts` already knows how long each welded run is. Tagging strokes as
  `frozen` / `liquid` (by run length, or better, by the local
  height-function slope) would replace this piece's length-threshold
  heuristic with the generator's own exact knowledge of the boundary, and
  would open up a whole family of "two materials, one theorem" pieces.
- **Non-diamond regions.** The arctic phenomenon happens for tilings of
  any simply connected region, where the frozen boundary becomes other
  algebraic curves (cardioids, etc.). Domino shuffling is diamond-only.
  Region-general sampling such as coupling-from-the-past on the height
  function would let the frozen shape itself be composed.
