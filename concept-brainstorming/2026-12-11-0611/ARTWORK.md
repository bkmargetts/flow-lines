# Thaw

*One random domino tiling of the Aztec diamond, AD(96). Plotted in two inks,
then half of it is washed away with clean water.*

## Statement

The arctic circle theorem (Jockusch–Propp–Shor, 1998) says that if you tile
a large Aztec diamond uniformly at random with dominoes, the tiling **freezes**
into perfect brick courses in the four corners and stays **liquid**,
meaning disordered, inside the circle inscribed in the diamond. Those are
the theorem's own words. Here only one of the four domino classes is inked.
Where it is frozen, its spines weld into ruled lines, so you get a solid cap.
Where it is liquid, it breaks into loose dashes. The result is a drop that
is hard and dark at the top and scattered towards the bottom. The
algorithm never mentions a circle, and nothing in the code shades anything.

The piece takes that vocabulary literally. Every stroke is sorted by what
the tiling did, not by where it sits on the page. Long welded runs are
frozen and get **waterproof pigment ink**. Isolated dashes are liquid and get
**water-soluble dye ink**. Once both are plotted, clean water is brushed
over the sheet. The frozen cap doesn't move. The liquid region thaws: its
dashes lift, bleed and bloom into soft blue, more as you go down. So the
wash is a physical version of the same phase boundary the mathematics
predicts.

Why this one survived the cull: the session started with four-colour
"weave" quilts, overprints of five independent tilings (the cap deepens
while the interior averages into a smooth gradient, which is pretty but
too soft), and a six-drop strip showing the circle sharpen as *n* grows
(didactic, but the small drops lost their presence). The single large drop
was the image I kept going back to. The two-ink split turned it from a
diagram into an object with a process behind it. Seed 31 won over five
others for two details. There is a notch where the liquid bites up into
the cap. And a handful of frozen **floes**, long ordered runs stranded inside the
disordered region, are pigment, so they survive the thaw as sharp black
bars floating in blue. Those floes are real long-range order inside the
liquid region, not decoration.

## Materials

| Item | Specification |
|---|---|
| Paper | Arches Aquarelle **hot-press** 300 gsm (140 lb), natural white, cut to A3 297 × 420 mm, portrait. It has to take a full water wash without cockling. |
| Pen 1: frozen | **Sakura Pigma Micron 05** (0.45 mm), Black: archival pigment, waterproof once dry. Preview hex `#1a1a1c`. |
| Pen 2: liquid | Refillable fineliner or plotter fountain pen (e.g. Platinum Preppy 03 in a pen adapter), filled with **Pilot Iroshizuku *Kon-peki*** (water-soluble dye, cerulean). Preview hex `#1f6fae`. Fill it fresh: the dye has to be fully soluble. |
| Wash | Clean distilled water. 25 mm (1") synthetic flat wash brush. Round size 8 for lifting. |
| Other | Board with gummed paper tape (or low-tack masking tape) to hold the sheet flat through plot and wash. Kitchen paper. A hairdryer on cold (optional). |

## Process

1. **Tape the sheet to a rigid board** on all four sides with gummed tape
   *before* plotting, and plot with the board on the bed. The sheet must not
   move between the two passes, and the tape stops it cockling when wet.
2. **Plot `artwork-layer-1-frozen.svg`** with the Pigma Micron 05 (black).
   47 strokes, about 2.3 m of line. It's quick.
3. **Let the pigment cure for at least 2 hours** (overnight is better).
   Pigma is waterproof once it has *fully* dried. Wash too early and the
   cap will grey.
4. Without moving the board, **plot `artwork-layer-2-liquid.svg`** with the
   Kon-peki pen. 1,089 dashes, about 6.3 m of line and about 5.8 m of pen-up
   travel. Leave it 10–15 minutes until the dye is touch-dry (it must
   still be soluble, so don't heat-set it).
5. **The thaw.** Tilt the board about 15° towards you (the bottom of the
   drop nearest you).
   - Load the flat brush with clean water and draw one horizontal pass
     just **below the black cap**. Don't touch the cap or its edge. Use a
     light, barely damp stroke here, so the top rows of dashes only soften.
   - Work downwards in overlapping horizontal passes, **reloading with more
     water each pass**. The lower third should be properly wet, so the
     dashes lift and run into soft blooms. Let the tilt pull the bleed
     downwards a little.
   - Leave the black floes alone. They're pigment, so the water will
     run round them and they'll stay crisp.
   - If a bloom pools into a hard-edged puddle, touch it with the corner of
     some kitchen paper. Don't scrub.
6. Leave it flat to dry for 2 hours, or until bone dry, *then* cut it off
   the board along the tape.
7. Sign and number in pencil, lower right, below the drop. No plotted
   text: the drop should stand alone.

The wash is the hand-made part, so every print in an edition comes out
different, even though the tiling (seed 31) is the same.

**Presentation:** float-mount on a white or very pale grey board in a
plain oak or white frame. The deckle-free cut edge should show. The work
needs a lot of empty paper around it. Don't crop.

## Plot settings

- Sheet: A3 portrait, 297 × 420 mm. SVGs are authored at physical size (`width="297mm"`, 4 px/mm).
- Drop: 206 mm wide (the arctic circle's diameter), tip 66 mm from the top edge, horizontally centred.
- Diamond order *n* = 96. Lattice unit ≈ 1.55 mm, so the cap's ruled lines sit 1.55 mm apart and liquid dashes are ≈ 3.1 mm long.
- Pen width: 0.5 mm nominal for both layers. Plot layer 1, then layer 2, same origin.
- Line totals: frozen 2.31 m ink / 0.35 m travel. Liquid 6.34 m ink / 5.78 m travel.
- Stroke order: `orderPlot` (reorder only; no chaining, so dominoes stay separate dashes).

## Reproduction

Everything comes from **seed 31**. There's no CLI command for `arctic`
(core-only, see Wishes), so a scratch script calls `generateArctic` and
`toSVG` from the built core. Save this as `thaw.mjs` **in the repo root**,
then run:

```sh
pnpm install && pnpm build
node thaw.mjs concept-brainstorming/2026-12-11-0611 31
# → seed 31: frozen 47 strokes, liquid 1089 strokes
```

```js
// thaw.mjs — "Thaw": one exact random domino tiling of the Aztec diamond,
// inked as a single class (the 'dissolve' look) and split into two pens by
// what the arctic circle theorem calls the regions: FROZEN welded brick
// runs (waterproof pigment) and LIQUID dashes (water-soluble dye, washed).
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const { generateArctic, toSVG } = await import(join(process.cwd(), 'packages', 'core', 'dist', 'index.js'));

const outDir = process.argv[2] ?? '.';
const SEED = Number(process.argv[3] ?? 31);
mkdirSync(outDir, { recursive: true });

const PX = 4;                  // px per mm
const SHEET_W = 297, SHEET_H = 420;
const ORDER = 96;              // AD(96): 9,312 dominoes
const DROP_W = 206;            // mm, width of the drop (the arctic circle's diameter)
const DROP_TOP = 66;           // mm from the top edge to the drop's tip
const FROZEN_MIN_DOMINOES = 10; // a welded run this long is frozen, wherever it sits

// Generate on a scratch page; the diamond is centred and fitted, so the
// lattice unit is known exactly.
const GEN = 2000, GEN_MARGIN = 0;
const r = generateArctic({ width: GEN, height: GEN, margin: GEN_MARGIN, seed: SEED, preset: 'dissolve', order: ORDER, wobble: 0.35 });
const unit = GEN / (2 * ORDER);                 // px per lattice unit on the scratch page
const cx = GEN / 2, cy = GEN / 2;
const topY = cy - ORDER * unit;                 // diamond's top vertex

const len = (pts) => { let s = 0; for (let i = 1; i < pts.length; i++) s += Math.hypot(pts[i].x - pts[i - 1].x, pts[i].y - pts[i - 1].y); return s; };

// Frozen: a run of >= FROZEN_MIN_DOMINOES welded dominoes, OR a run that
// spans (nearly) the full width of the diamond at its height — near the tip
// the rows are short because the diamond is narrow there, not because the
// tiling is disordered.
const classify = (pts) => {
  const L = len(pts);
  if (L >= FROZEN_MIN_DOMINOES * 2 * unit) return 'frozen';
  const y = pts.reduce((a, p) => a + p.y, 0) / pts.length;
  const chord = 2 * Math.max(0, y - topY) + 2 * unit; // 45° diamond, plus one domino of slack at the tip
  return chord > 0 && L >= 0.85 * chord ? 'frozen' : 'liquid';
};

// Place: the drop is (√2·n) wide, from the tip (−n) to the circle's bottom
// (+n/√2) tall. Scale so its width is DROP_W, centre it, tip at DROP_TOP.
const k = (DROP_W * PX) / (Math.SQRT2 * ORDER * unit);
const place = (p) => ({ x: (p.x - cx) * k + (SHEET_W * PX) / 2, y: (p.y - topY) * k + DROP_TOP * PX });

const lines = r.lines.map((l) => ({ points: l.points.map(place), layer: classify(l.points) }));
const W = SHEET_W * PX, H = SHEET_H * PX;
const phys = { physicalWidth: `${SHEET_W}mm`, physicalHeight: `${SHEET_H}mm`, strokeWidth: 0.5 * PX };

const pick = (name) => ({ lines: lines.filter((l) => l.layer === name), width: W, height: H, seed: SEED });
writeFileSync(join(outDir, 'artwork-layer-1-frozen.svg'), toSVG(pick('frozen'), { ...phys, strokeColor: '#1a1a1a' }));
writeFileSync(join(outDir, 'artwork-layer-2-liquid.svg'), toSVG(pick('liquid'), { ...phys, strokeColor: '#1f6fae' }));
const f = pick('frozen').lines.length, q = pick('liquid').lines.length;
console.log(`seed ${SEED}: frozen ${f} strokes, liquid ${q} strokes`);
```

The frozen/liquid split uses the tiling's own long-range order: a welded
run of ≥ 10 dominoes, or a run spanning ≥ 85 % of the diamond's width at
its height (near the tip, rows are short because the diamond is narrow
there). Everything else is liquid.

### Preview

`preview.png` approximates the finished, washed piece. Each layer is
rasterized with `scripts/svg-to-png.mjs` and composited (multiply) onto
warm paper. The liquid layer gets a vertical gradient of Gaussian bloom
standing in for the wash. It's an impression, not a simulation of
watercolour.

```sh
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-11-0611/artwork-layer-1-frozen.svg F.png --width 1600 --stroke '#000'
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-11-0611/artwork-layer-2-liquid.svg L.png --width 1600 --stroke '#000'
python3 wash.py F.png L.png preview.png   # then resized to 1200 px wide
```

```python
import sys, numpy as np
from PIL import Image, ImageFilter
F, L, out = sys.argv[1:4]
paper = np.array([244,240,232], float)/255   # cold-press-ish warm white
frozen_ink = np.array([26,26,28], float)/255
liquid_ink = np.array([31,111,174], float)/255
f = 1 - np.asarray(Image.open(F).convert('L'), float)/255
lim = Image.open(L).convert('L')
l = 1 - np.asarray(lim, float)/255
H, W = l.shape
ys = np.where(l.sum(1) > 0)[0]; y0, y1 = ys.min(), ys.max()
t = np.clip((np.arange(H) - y0) / (y1 - y0), 0, 1)[:, None]  # 0 at top of liquid, 1 at bottom
inv = Image.fromarray((l*255).astype(np.uint8))
b1 = np.asarray(inv.filter(ImageFilter.GaussianBlur(3)), float)/255
b2 = np.asarray(inv.filter(ImageFilter.GaussianBlur(9)), float)/255
b3 = np.asarray(inv.filter(ImageFilter.GaussianBlur(22)), float)/255
# dye lifts and spreads: line keeps less of itself further down, bloom grows
crisp = l * (1 - 0.8*t)
bloom = b1*0.9*(0.3+0.7*t) + b2*1.8*t + b3*2.6*t**1.5
cov_l = np.clip(crisp + 0.55*bloom, 0, 0.8)
# multiply layers (transparent dye over pigment)
img = paper[None,None,:] * (1 - cov_l[...,None]*(1-liquid_ink[None,None,:]))
img = img * (1 - np.clip(f,0,1)[...,None]*(1-frozen_ink[None,None,:]))
# faint paper grain
rng = np.random.default_rng(1)
img = img * (1 - 0.025*rng.random((H,W,1)))
Image.fromarray((np.clip(img,0,1)*255).astype(np.uint8)).save(out)
```

## Wishes

- **`flow-lines arctic` CLI command** with `--split-layers`. The generator
  is core-only, so this needed a scratch script.
- **Order-based layer split in the generator itself**: an option that tags
  welded runs as `frozen`/`liquid` by run length, instead of only by domino
  class. The theorem's two phases are what make the drawing work, and they
  should be a pen-layer choice.
- **Fit to the drop, not the diamond.** With a single inked class, three
  quarters of the diamond's bounding box is blank paper, so the generator's
  centring puts the visible drop high and narrow. A `fit: 'ink'` option
  that fits the bounding box of the marks would avoid the manual re-placement.
- A **wash / bloom preview mode** in `svg-to-png.mjs` (per-layer blur keyed
  to a gradient) for judging pieces that plan for water-soluble inks.
