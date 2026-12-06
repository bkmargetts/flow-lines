# Where Two Chances Agree

*Two-colour pen plot on A3 — Prussian blue and vermilion, overprinted in exact register.*

## Statement

A domino tiling of the Aztec diamond, chosen *exactly uniformly at random*,
does something nobody asks it to: its corners freeze into perfect brick
courses while the middle stays liquid, and the border between order and
chaos converges to a circle (the arctic circle theorem). Here only one of
the four domino classes is inked, so the frozen corner becomes a solid
wedge of welded rules that breaks, at a ragged arc, into dissolving dashes —
a drop.

The drop is drawn **twice**, from two independent random tilings (seeds 11
and 29), one in blue and one in vermilion, through one fixed frame. Where
the two chances are forced to agree — the frozen wedge, decided entirely by
the shape of the diamond — the two pens lay their lines on top of each other
and the colour cancels into a near-black brown. Where chance is free, the
inks separate. And at the frontier, the *place where certainty ends* is
itself random: the arctic boundary fluctuates (on the n^⅓ scale of the
Airy process), so the cap is fringed with two distinct tide lines, vermilion
riding above blue. Up close, the body of the drop is a tweed of three
colours — blue, red, and the dark dashes where both tilings happened to put
the same domino.

From across a room it is a single calm, dark-capped drop on warm paper.
Close up it is a record of two coin-tossing processes, coloured by exactly
where they agree. Nothing is shaded; all of the tone is combinatorics.

**Why this survived the cull.** The session started with the Arctic
generator (new, never used in the studio) and rendered its presets, the
upright/diamond turns, and one/two/four-class markings, as two- and
three-seed overlays. The four-class weave and upright variants read as
even grey texture. Three seeds in three inks turned muddy. The
"horizontals" lens was handsome but symmetric and inert. What survived was the
single-class drop with two seeds. The first overlays showed misregistered,
interleaved stripes even in the frozen wedge, because `generateArctic` fits
each seed to *its own* inked extent. The final script rebuilds the spines
from the exported `shuffleAztec` and places every seed in the *same* frame
(the full diamond's geometry), so agreement really is coincident ink. The
form is then fitted to its visible extent (the circle's width, apex to foot),
so the drop fills the sheet, and it sits slightly low to balance its heavy cap.

## Materials

- **Paper:** A3 (297 × 420 mm) hot-press cotton rag, warm white / ivory
  (≈ #f3eee2), 300 gsm — e.g. Arches Aquarelle Hot Press Natural White or
  Hahnemühle Museum Etching. Smooth surface is essential: the frozen wedge
  is ~260 ruled lines 0.73 mm apart.
- **Pen 1 — Prussian blue** (#1f3f6b): 0.4 mm gel or archival fineliner,
  e.g. Uni-ball Signo UM-151 0.38 Blue-Black, or Sakura Pigma Micron 05 Blue.
- **Pen 2 — Vermilion** (#d0442a): 0.4 mm, e.g. Uni-ball Signo UM-151 0.38
  Red-Orange (or Vermilion if available), or Pentel EnerGel 0.4 Orange-Red.
  Use a transparent-ish ink. The overprint in the cap should read as a dark
  brown-black, not as red sitting on top of blue.
- Low-tack drafting tape (registration), pencil (HB) for the inscription.
- Optional: float mount in a white-oak frame with a 50 mm off-white spacer.

## Process

1. Tape the sheet to the plotter bed by all four corners, portrait. **Do not
   move it again until both passes are done.** Registration is the piece.
2. Home the plotter. Plot `artwork-layer-1.svg` with the **Prussian blue**
   0.4 mm pen. ~6,700 strokes, ~21.5 m of line. Use a moderate speed (fine
   ruled lines suffer from fast pen-down acceleration).
3. Let dry **20 minutes** (gel ink on cotton rag; longer if humid). Check
   the cap with a fingertip on the margin side first.
4. Without touching the paper, swap to the **vermilion** 0.4 mm pen and plot
   `artwork-layer-2.svg` from the same origin. ~6,700 strokes, ~21.5 m.
   In the cap, the vermilion lines should land on the blue ones; a hairline
   of colour peeking out on one side is fine (the tilings' 0.09 mm hand
   wobbles are independent, by design). A whole-line offset is not fine. If
   that happens, the origin moved, so re-home before continuing.
5. Dry overnight before handling.
6. In pencil, below the drop's foot, centred:
   `AD(240) · seeds 11 & 29 · class N` at left, title at right, signature
   and date. Keep it small; the lower 18% of the sheet is meant to be quiet.
7. Present float-mounted so the paper's deckle/edges are visible, or behind
   a 60 mm window mat.

`artwork.svg` is the combined colour preview (both layers, multiply-blended
on a paper-tone background). It is **not** for plotting.

## Plot settings

| | |
|---|---|
| Sheet | A3 portrait, 297 × 420 mm |
| Drawing | visible form 249 mm wide × ~300 mm tall; margin ≥ 24 mm |
| Order of plotting | layer 1 (blue) → dry 20 min → layer 2 (vermilion) |
| Pen width | 0.4 mm both layers (SVG stroke = 1.6 user units at 4 units/mm) |
| Lattice pitch | 0.733 mm (cap coverage ≈ 55% per pen) |
| Ink per layer | ≈ 21.5 m drawn, ~6,700 strokes (orderPlot reordered) |
| Units | SVG `width="297mm" height="420mm"`, viewBox 1188 × 1680 |

## Reproduction

From the repo root, at the commit this folder landed on:

```sh
pnpm install && pnpm build
node where-two-chances-agree.mjs concept-brainstorming/2026-12-06-0606
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-06-0606/artwork.svg \
  concept-brainstorming/2026-12-06-0606/preview.png --width 1600
```

with the following scratch script saved as `where-two-chances-agree.mjs`
(it uses only the public core API: `shuffleAztec`, `dominoClass`,
`applyHandDrawnStyle`, `orderPlot`, `toSVG`, `toSVGLayers`):

```js
// "Where Two Chances Agree" — two exact uniform domino tilings of the Aztec
// diamond AD(240), seeds 11 and 29, both inking only the N class, drawn in ONE
// fixed frame so they register exactly. Run from the repo root after `pnpm build`:
//   node where-two-chances-agree.mjs <outDir>
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
const { shuffleAztec, dominoClass, applyHandDrawnStyle, orderPlot, toSVG, toSVGLayers } =
  await import(resolve('packages/core/dist/index.js'));

const ORDER = 240, SEEDS = [11, 29], CLS = 'N';
const K = 4;                          // px per mm
const W = 297 * K, H = 420 * K;       // A3 portrait
const MARGIN = 24 * K, LIFT = -0.035, WOBBLE = 0.35, PEN_MM = 0.4;
const INKS = { 'pen-1': '#1f3f6b', 'pen-2': '#d0442a' };

// Spines of one domino class welded into collinear runs, lattice units, y down.
function spines(order, seed, cls) {
  const segs = [];
  for (const d of shuffleAztec(order, seed)) {
    if (dominoClass(d, order) !== cls) continue;
    segs.push(d.h ? { a: [d.x, -(d.y + 0.5)], b: [d.x + 2, -(d.y + 0.5)], h: true }
                  : { a: [d.x + 0.5, -d.y], b: [d.x + 0.5, -(d.y + 2)], h: false });
  }
  const key = (p) => `${p[0] * 2},${p[1] * 2}`;
  const ends = new Map();
  for (const s of segs) for (const p of [s.a, s.b]) { const k = key(p); (ends.get(k) ?? ends.set(k, []).get(k)).push(s); }
  const used = new Set(); const out = [];
  for (const s of segs) {
    if (used.has(s)) continue; used.add(s);
    const pts = [s.a, s.b];
    for (const end of [0, 1]) for (;;) {
      const tip = end ? pts[pts.length - 1] : pts[0];
      const c = (ends.get(key(tip)) ?? []).find((c) => !used.has(c) && c.h === s.h);
      if (!c) break; used.add(c);
      const other = key(c.a) === key(tip) ? c.b : c.a;
      end ? pts.push(other) : pts.unshift(other);
    }
    out.push(pts);
  }
  return out;
}

// One frame for every seed (fit the visible form: circle width √2·n,
// apex-to-foot height (1+1/√2)·n) → frozen runs land on identical coordinates.
const vw = Math.SQRT2 * ORDER, vh = (1 + Math.SQRT1_2) * ORDER;
const k = Math.min((W - 2 * MARGIN) / vw, (H - 2 * MARGIN) / vh);
const cx = W / 2, cy = (H - vh * k) / 2 - LIFT * H + ORDER * k;
const lines = [];
SEEDS.forEach((seed, i) => {
  let res = { width: W, height: H, seed, lines: spines(ORDER, seed, CLS).map((pts) => ({
    layer: `pen-${i + 1}`, points: pts.map(([x, y]) => ({ x: cx + x * k, y: cy + y * k })),
  })) };
  res = applyHandDrawnStyle(res, { amplitude: WOBBLE, wavelength: 90, jitter: WOBBLE * 0.3, seed });
  lines.push(...orderPlot(res).lines);
});
const result = { width: W, height: H, seed: SEEDS[0], lines };
const common = { strokeWidth: PEN_MM * K, physicalWidth: '297mm', physicalHeight: '420mm' };

const out = resolve(process.argv[2] ?? '.');
mkdirSync(out, { recursive: true });
writeFileSync(join(out, 'artwork.svg'), toSVG(result, { ...common, includeBackground: true,
  backgroundColor: '#f3eee2', layerColors: INKS, layerBlend: { 'pen-1': 'multiply', 'pen-2': 'multiply' } }));
for (const { layer, svg } of toSVGLayers(result, { ...common, strokeColor: '#000000' }))
  writeFileSync(join(out, `artwork-layer-${layer.slice(4)}.svg`), svg);
console.log('lines', lines.length);
```

Expected sha256:

```
e18b1b625a8c1a4d04456ca31d3e43d6a22727dd12987da7eaec8309145f3dcc  artwork-layer-1.svg
bb41c0e05c36945ae7fb0782580a7e214599daf642233033ac2d1c7730cedc78  artwork-layer-2.svg
df3c6760c23beda3aa2314c9074a81031c93accb8e679fa4616a1f655f356758  artwork.svg
```

## Wishes

- **A fixed-frame option for `generateArctic`** (e.g. `fit: 'diamond'`).
  It currently fits the *inked* marks' bounding box, which differs per seed,
  so two seeds can't be overlaid in register without rebuilding the spines
  outside the generator. Fitting to the visible form (circle + inked corner)
  rather than the whole diamond would also be a useful option.
- **An `arctic` CLI command** with `--split-layers`. The generator exists in
  core and in the web app, but not in the CLI.
- **Seed-ensemble rendering:** "draw N independent samples in one frame, one
  pen each" is a general device (it shows what's forced versus what's chance)
  and would suit marbling, conway and fracture as well.
