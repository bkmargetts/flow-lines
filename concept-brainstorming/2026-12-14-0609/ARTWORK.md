# Cardinal

*Four sheets, one floor. Plotted ink on cotton rag, hung as a cross.*

![preview](preview.png)

## Artist statement

Take a diamond-shaped floor of 39,480 squares and tile it with 19,740
dominoes — every possible tiling equally likely, chosen by a single roll
of the dice (domino shuffling, seed 7). Nothing in that rule mentions a
circle. But at this size the tiling does something strange: near the four
points of the diamond the dominoes *freeze* into perfect brick courses,
all lying the same way, while inside an almost exact inscribed circle they
stay liquid and disordered. Mathematicians call the boundary the
**arctic circle**.

The frozen corners differ by which way their dominoes face, so the
dominoes fall into four classes — and the generator, with a cartographer's
dry humour, names them **N, E, S, W**. *Cardinal* takes that literally.
The one tiling is split across four sheets, one class each. On every
sheet the same thing happens: a solid wedge of welded rules at the class's
own compass point, a white seismic crack where the order breaks, and then
the circle — dashes thinning to paper as they move away from home. Each
sheet is a drop, a flame, a comet, pointing outward.

Hung as a cross with the middle square left empty, the four drops all
point away from the centre and trail their dissolving tails toward it.
The empty square of wall in the middle is the actual subject: the only
place where the whole tiling exists. Stack the four sheets on a light box
and they register exactly — every domino in the diamond accounted for,
none twice — but on the wall they are kept apart, and the viewer has to
assemble the floor in their head.

Why this survived the cull: I tried the generator's own presets first —
four inks overlaid in one diamond (a pleasant quilt, but the liquid centre
went to an even multicoloured mush, the mathematics hidden in its own
noise), cream-on-navy versions, the horizon cut. Every single-sheet
version said "algorithm". Splitting the classes made each sheet almost
empty — mostly paper, one committed black wedge, one gradient — which is
exactly what restraint in pen-and-ink looks like, and it turned a
diagram into an object with a hanging plan. Order 100 was too coarse
(dashes read as Morse), order 180 clogged a 0.3 mm nib into grey; order
140 keeps the white crack lines in the frozen wedge crisp, and those
cracks are the most beautiful thing on the sheets.

## Materials

- **Paper** — 4 sheets, 240 × 240 mm, cut from Arches Aquarelle
  **hot-press** 300 gsm, natural white (≈ `#f5f1e8`). Hot-press is
  essential: 0.3 mm dashes 1.4 mm long must sit crisp, not feather into
  cold-press tooth. Cut from one full sheet so the four share a tone.
- **Pen** — one pen for the whole edition: **Sakura Pigma Micron 03
  (0.35 mm), Black `#1d1f26`** — pigment, archival, waterproof. Use a
  fresh pen for each sheet (each is ~2,300 strokes; a tired nib greys the
  frozen wedge, and the wedges must match in value across the set).
- **Mounting** — four identical float mounts: each sheet floated on 5 mm
  foam-board risers on a warm-grey backing (Colorplan *Smoke* ≈
  `#d9d6cf`), in thin natural-oak box frames, glazing set off the paper.
- Low-tack drafting tape, a light box (for the registration check),
  soft pencil, kneadable eraser.

## Process

1. **Cut** the four 240 × 240 mm squares. On the back of each, lightly
   pencil its letter (N / E / S / W) and an arrow toward the top edge as
   plotted — the arrow is how you hang it later.
2. **Plot `artwork-n.svg`** on sheet N: paper 240 × 240 mm, origin at
   the top-left corner, Micron 03, pen-down speed slow (≤ 25 mm/s — the
   frozen wedge is hundreds of 0.7 mm-spaced rules and a fast pen
   rattles them into each other). Leave it flat 10 min.
3. Repeat with fresh pens: **`artwork-e.svg`** on sheet E,
   **`artwork-s.svg`** on sheet S, **`artwork-w.svg`** on sheet W.
   Identical paper position each time (tape a corner jig to the bed) —
   the four files share one placement, so a consistent origin means the
   set registers.
4. **Registration check (optional, and worth it):** stack N and S on the
   light box, aligned by their paper edges. Their wedges sit at opposite
   points of the same diamond and their liquid dashes should interleave
   without touching. Add E and W: the full tiling appears. If one sheet
   sits off, re-plot it — the set should be *able* to assemble.
5. Erase pencil only on the back, nothing on the front. No wash, no
   signature on the image — sign each sheet lower-right on the back
   with the letter and edition number.
6. **Float-mount** each sheet in its frame with the arrow up.
7. **Hang as a cross** with an empty square in the middle:
   - N above the empty square, wedge pointing **up**;
   - S below it, wedge pointing **down**;
   - E to the right, wedge pointing **right**;
   - W to the left, wedge pointing **left**.
   Gap between frames = 70 mm all round, so the empty middle is
   exactly one frame-sized square. The whole piece occupies roughly
   1 × 1 m of wall. Light it evenly — no spotlight on the centre; the
   empty square should be just wall.

## Plot settings

| | |
|---|---|
| Sheets | 4 × 240 × 240 mm (fits any A3 plotter bed) |
| Margin | 22 mm (diamond fitted inside 196 mm square) |
| Pen | 0.3 mm nominal, single pen, black — same for all four |
| Domino cell | 0.70 mm on paper; dashes 1.4 mm |
| Strokes | N 2,333 · E 2,279 · S 2,273 · W 2,310 |
| Order | `orderPlot` only (reordered, never chained — chaining would fuse neighbouring dominoes and round off their ends) |

## Reproduction

The arctic generator has no CLI command, and its built-in marks weld
*across* classes (an N spine can fuse with a collinear S spine), so the
four single-class sheets are produced by a scratch script against the
built core package, using the exported exact sampler `shuffleAztec` and
`dominoClass`. Byte-for-byte reproducible:

```sh
pnpm install && pnpm --filter @flow-lines/core build
node cardinal.mjs concept-brainstorming/2026-12-14-0609   # from repo root
```

```js
// cardinal.mjs — run from the repo root after `pnpm --filter @flow-lines/core build`:
//   node cardinal.mjs <outDir>
// One exactly-uniform domino tiling of the Aztec diamond AD(140), split by
// domino class onto four 240×240 mm sheets that share one placement, so the
// four sheets register exactly if stacked.
import { mkdirSync, writeFileSync } from 'node:fs';
import { join, resolve } from 'node:path';

const core = await import(resolve(process.cwd(), 'packages/core/dist/index.js'));
const { shuffleAztec, dominoClass, applyHandDrawnStyle, orderPlot, toSVG, pageMetrics } = core;

const outDir = resolve(process.argv[2] ?? '.');
mkdirSync(outDir, { recursive: true });

const ORDER = 140;      // AD(140): 19,740 dominoes
const SEED = 7;         // the tiling
const PX = 3;           // BASE_PX_PER_MM
const PEN_MM = 0.3;
const MARGIN_MM = 22;

const m = pageMetrics({ id: 'custom', name: '240x240', widthMm: 240, heightMm: 240 }, 'portrait', PX);
const W = m.widthPx, H = m.heightPx, margin = MARGIN_MM * PX;
const dominoes = shuffleAztec(ORDER, SEED);

// Each domino's spine spans its full length, so collinear neighbours weld.
const spine = (d) => d.h
  ? [{ x: d.x, y: -(d.y + 0.5) }, { x: d.x + 2, y: -(d.y + 0.5) }]
  : [{ x: d.x + 0.5, y: -d.y }, { x: d.x + 0.5, y: -(d.y + 2) }];

// Weld touching collinear spines (same logic as core arctic/marks.ts, but
// per class only, so no run ever crosses onto another sheet's class).
function weld(segs) {
  const k = (p) => `${Math.round(p.x * 2)},${Math.round(p.y * 2)}`;
  const ends = new Map();
  for (const s of segs) for (const p of s) { const kk = k(p); if (!ends.has(kk)) ends.set(kk, []); ends.get(kk).push(s); }
  const isH = (s) => Math.abs(s[0].y - s[1].y) < 1e-9;
  const used = new Set(); const out = [];
  for (const s of segs) {
    if (used.has(s)) continue; used.add(s);
    const pts = [s[0], s[1]];
    for (const end of [0, 1]) for (;;) {
      const tip = end === 0 ? pts[0] : pts[pts.length - 1];
      let grew = false;
      for (const c of ends.get(k(tip)) ?? []) {
        if (used.has(c) || isH(c) !== isH(s)) continue;
        const other = k(c[0]) === k(tip) ? c[1] : c[0];
        used.add(c); end === 0 ? pts.unshift(other) : pts.push(other); grew = true; break;
      }
      if (!grew) break;
    }
    out.push(pts);
  }
  return out;
}

// One shared fit (the whole diamond) for all four sheets.
const all = dominoes.flatMap(spine);
const x0 = Math.min(...all.map((p) => p.x)), x1 = Math.max(...all.map((p) => p.x));
const y0 = Math.min(...all.map((p) => p.y)), y1 = Math.max(...all.map((p) => p.y));
const kf = Math.min((W - 2 * margin) / (x1 - x0), (H - 2 * margin) / (y1 - y0));
const ox = (W - (x1 - x0) * kf) / 2, oy = (H - (y1 - y0) * kf) / 2;
const place = (p) => ({ x: (p.x - x0) * kf + ox, y: (p.y - y0) * kf + oy });

for (const cls of ['N', 'E', 'S', 'W']) {
  const segs = dominoes.filter((d) => dominoClass(d, ORDER) === cls).map(spine);
  let res = { lines: weld(segs).map((pts) => ({ points: pts.map(place) })), width: W, height: H, seed: SEED };
  res = applyHandDrawnStyle(res, { amplitude: 0.35, wavelength: 90, jitter: 0.105, seed: SEED });
  res = orderPlot(res);   // reorder only — chaining would fuse dominoes
  writeFileSync(join(outDir, `artwork-${cls.toLowerCase()}.svg`),
    toSVG(res, { strokeWidth: PEN_MM * PX, physicalWidth: `${m.widthMm}mm`, physicalHeight: `${m.heightMm}mm` }));
  console.log(cls, res.lines.length, 'strokes');
}
```

Expected SHA-256:

```
e90f85c6505b44dd51ad64ed4ae2bb3fc9733d2b8947c047e72d9f8311be3f77  artwork-e.svg
3f55e5850fd4e0dac5f5d0ac9b589595219fa8534cd601ab624a736f97216163  artwork-n.svg
1fbc3984837d8b069e499dee4196622fdbaa1f3c0dd30a99cb6e65244c2ee81c  artwork-s.svg
8e2eb0c6a68f774f193549202db4ccd919b1ad8a5e34dbf1f15a3fd8e4e0e3c7  artwork-w.svg
```

`preview.png` is a mock-up of the hang: each SVG rasterised with
`node scripts/svg-to-png.mjs artwork-<c>.svg <c>.png --width 700
--background '#f5f1e8' --stroke '#1d1f26'`, then the four tiles composed
as a cross (70 px gaps, empty centre) on `#d9d6cf` with a small drop
shadow, in a scratch PIL script.

## Wishes

- **Per-class marks in `generateArctic`** — `marks: ['E']` (any subset
  of classes, welded only within class) would make this piece a CLI
  one-liner instead of a re-implemented weld.
- **An `arctic` CLI command** with `--split-layers` that splits *after*
  per-class welding, so multi-pen plots don't mis-assign cross-class runs.
- A **fit-to-class option** that centres a single class's drop on its
  sheet (here the shared fit is deliberate, for registration — but a
  standalone single sheet would want it centred).
