# Liquid Region

*Two inks, one hundred threads, one random tiling. 297 × 297 mm.*

![preview](preview.png)

## Artist statement

Tile an Aztec diamond — a staircase lozenge of squares — with dominoes,
choosing uniformly at random among the astronomically many ways to do it,
and something strange happens. Near the four corners there is no
randomness at all: every domino is forced, stacked in perfect rows. Only
inside an inscribed circle — the *arctic circle* of Jockusch, Propp and
Shor — is there any freedom. Mathematicians call the outside the **frozen
region** and the inside the **liquid region**.

Every tiling hides two families of threads. Read the dominoes one way and
fifty unbroken lines run from the left edge to the right, never touching
one another; read them the opposite way and fifty more appear. They are
the contour lines of the tiling's hidden height function. This piece draws
nothing else: the madder family and the indigo family, each one pen, each
thread a single continuous stroke.

Where the tiling is frozen the threads have no choice. At the top only
the indigo family is present, stacked as ruled lines; at the bottom only
the madder; at the left and right the two families cross as a rigid
diagonal net, as regular as an engraver's ruling. At the circle the net
goes slack. The threads lie down, wander, and twist around each other
into little braided cords — every diamond-chain in the interior is two
threads swapping places in the same column of dominoes. Nothing in the
drawing marks the circle; it appears only because the lines stop being
obliged.

Why this survived: the session began with the repo's new Arctic
generator, whose native marks (domino spines) render the theorem as grey
speckle — accurate, but a diagram. Thirty-odd renders later (single-class
teardrops in white on navy, two-seed overprints, mountain readings,
reflected horizons) it was this reinterpretation — the tiling's lattice
paths instead of its dominoes — that stopped me. From across a room it is
a quiet textile lozenge with a clear round "weave change" in it; at
reading distance it is braid, lace and netting. It looks hand-made
precisely in the place where the mathematics stops being certain.
Order 50 was chosen over 100–150 because the braids stay legible as
cords at the wall rather than averaging into a tint.

## Materials

- **Paper:** Arches Aquarelle Hot Press 300 gsm, *natural white*
  (≈ #f2ece0), one A3 sheet trimmed to **297 × 297 mm** before plotting
  (keep the offcut for pen tests). Hot-press is essential: the braids are
  2.5 mm diamonds and need a smooth surface to stay crisp.
- **Pen 1 — madder:** Sakura Pigma Micron 05 (0.45 mm), *Red* — target
  colour madder lake **#a8352f**.
- **Pen 2 — indigo:** Sakura Pigma Micron 05 (0.45 mm), *Blue Black* —
  target colour indigo **#22385a**.
  (Any archival pigment fineliner at 0.4–0.5 mm in a brick red and a deep
  blue-black works; both inks must be pigment, not dye, since the indigo
  crosses wet-dry over the madder at every lattice intersection.)
- Low-tack drafting tape; a scrap of the same paper for a test stroke.
- Mounting: float-mounted on a 400 × 400 mm cotton-rag backing (cream),
  in a 20 mm deep oak or white box frame with a 15 mm spacer. The sheet
  floats with its deckle-free trimmed edges visible.

## Process

1. Trim the A3 sheet to 297 × 297 mm. Tape it squarely to the plotter
   bed (top-left corner at the plotter origin, edges square to the axes).
   Do not move it until step 5.
2. Load the **madder** pen. Make a short test stroke on the offcut to
   prime the nib.
3. Plot **`artwork-layer-1-madder.svg`** at 100 % scale (the SVG is
   297 × 297 mm; no rescaling). 50 continuous threads, ~7.8 m of line —
   allow ~10–15 min at a moderate speed (≈ 40 mm/s); keep the pen-down
   speed slow enough that the 45° bends stay crisp.
4. Let the madder dry for **at least 20 minutes** (Micron pigment is
   touch-dry in seconds but the crossings are rubbed by the second nib —
   give it time so the red doesn't smear into the blue).
5. Without moving the sheet, swap to the **indigo** pen and plot
   **`artwork-layer-2-indigo.svg`**. Same scale, same origin — the two
   layers share one coordinate frame, so they register exactly.
   Dark-over-light is deliberate: any slight blooming at crossings is
   hidden in the blue-black.
6. Leave flat for an hour, then remove tape by peeling *away* from the
   drawing.
7. Sign lightly in graphite, lower right corner, below the lowest madder
   rule; on the back write: *Liquid Region — Aztec diamond n = 50,
   tiling seed 1*.
8. Float mount as above. Hang with the sheet square (not on point) — the
   lozenge sits inside the square.

`artwork.svg` is the composite of both layers with the inks assigned —
for preview and archive only; plot the two layer files.

## Plot settings

| | |
|---|---|
| Sheet | 297 × 297 mm (A3 trimmed), square |
| Margin | 22 mm to the lozenge's points |
| Pen width | 0.45 mm both layers (SVG stroke width 1.8 user units at 4 units/mm) |
| Layer order | 1 madder → 2 indigo |
| Strokes | 50 per layer — each thread is one unbroken stroke |
| Pen travel | ≈ 7.76 m drawn per layer; threads are ordered top to bottom and plotted boustrophedon (alternate directions), so pen-up travel is only the short hop between neighbouring thread ends |
| Lattice unit | 2.53 mm (line pitch in the frozen stacks; 1.79 mm in the crossed net) |

## Reproduction

There is no CLI command for the lattice-path reading, so the piece is
generated by a scratch script that imports the built core package and uses
only its exported `shuffleAztec` (the seeded tiling sampler behind
`generateArctic`), `dominoClass`, and `toSVG`. From the repo root:

```sh
pnpm install && pnpm build
node liquid-region.mjs concept-brainstorming/2026-12-03-0614
node scripts/svg-to-png.mjs concept-brainstorming/2026-12-03-0614/artwork.svg \
  concept-brainstorming/2026-12-03-0614/preview.png --width 1600 --background '#f2ece0'
```

Parameters: order **n = 50**, tiling seed **1**, square 297 mm sheet,
22 mm margin, 0.45 mm pen, 4 SVG units per mm (this also fixes where
`toSVG`'s corner-vs-curve smoothing kicks in, so keep it at 4 for
byte-identical output). The script asserts each family welds into exactly
n threads.

`liquid-region.mjs`:

```js
// Liquid Region — the two families of non-intersecting lattice paths hidden in
// one uniformly random domino tiling of the Aztec diamond (order 50, seed 1).
// Run from the repo root after `pnpm build`:
//   node liquid-region.mjs <outDir>
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';
const { shuffleAztec, dominoClass, toSVG } = await import(
  new URL('packages/core/dist/index.js', `file://${process.cwd()}/`).href
);

const ORDER = 50;          // Aztec diamond order n: n threads per family
const SEED = 1;            // the tiling
const SHEET_MM = 297;      // square sheet, cut from A3
const MARGIN_MM = 22;
const PX = 4;              // px per mm in the SVG user space
const PEN_MM = 0.45;
const INKS = { madder: '#a8352f', indigo: '#22385a' };

// One family of paths: the `flat` class contributes a horizontal run through
// the domino's centre line, every vertical domino a unit diagonal (up for
// class `upCls`, down otherwise). With (N, E) and (S, W) each family welds
// into exactly n non-intersecting threads — the level lines of the tiling's
// height function, read from the top and from the bottom.
function family(dominoes, flat, upCls) {
  const segs = [];
  for (const d of dominoes) {
    const c = dominoClass(d, ORDER);
    if (c === flat) segs.push([[d.x, d.y + 0.5], [d.x + 2, d.y + 0.5]]);
    else if (!d.h) {
      segs.push(c === upCls
        ? [[d.x, d.y + 0.5], [d.x + 1, d.y + 1.5]]
        : [[d.x, d.y + 1.5], [d.x + 1, d.y + 0.5]]);
    }
  }
  return weld(segs);
}

// Chain unit segments that share endpoints into maximal polylines.
function weld(segs) {
  const key = (p) => `${p[0]},${p[1]}`;
  const adj = new Map();
  segs.forEach((s, i) => s.forEach((p) => {
    if (!adj.has(key(p))) adj.set(key(p), []);
    adj.get(key(p)).push(i);
  }));
  const deg = (p) => adj.get(key(p)).length;
  const used = new Array(segs.length).fill(false);
  const order = [...segs.keys()].filter((i) => deg(segs[i][0]) === 1 || deg(segs[i][1]) === 1)
    .concat([...segs.keys()]);
  const paths = [];
  for (const i0 of order) {
    if (used[i0]) continue;
    used[i0] = true;
    let s = segs[i0];
    if (deg(s[0]) !== 1 && deg(s[1]) === 1) s = [s[1], s[0]];
    const pts = [s[0], s[1]];
    let cur = s[1];
    for (;;) {
      const nx = adj.get(key(cur)).find((j) => !used[j]);
      if (nx === undefined) break;
      used[nx] = true;
      const t = segs[nx];
      cur = key(t[0]) === key(cur) ? t[1] : t[0];
      pts.push(cur);
    }
    paths.push(pts);
  }
  return paths;
}

const dominoes = shuffleAztec(ORDER, SEED);
const fams = { madder: family(dominoes, 'S', 'W'), indigo: family(dominoes, 'N', 'E') };
for (const [name, p] of Object.entries(fams)) {
  if (p.length !== ORDER) throw new Error(`${name}: expected ${ORDER} threads, got ${p.length}`);
}

// Fit the diamond to the sheet (lattice y points up, SVG y points down).
const all = Object.values(fams).flat().flat();
const x0 = Math.min(...all.map((p) => p[0])), x1 = Math.max(...all.map((p) => p[0]));
const y0 = Math.min(...all.map((p) => p[1])), y1 = Math.max(...all.map((p) => p[1]));
const W = SHEET_MM * PX, H = SHEET_MM * PX, m = MARGIN_MM * PX;
const k = Math.min((W - 2 * m) / (x1 - x0), (H - 2 * m) / (y1 - y0));
const ox = (W - (x1 - x0) * k) / 2, oy = (H - (y1 - y0) * k) / 2;
const place = ([x, y]) => ({ x: (x - x0) * k + ox, y: (y1 - y) * k + oy });

// Plot order: threads sorted top to bottom by their mean height, alternate
// threads reversed (boustrophedon) so the pen never travels back across.
function threads(paths, layer) {
  return paths
    .map((p) => p.map(place))
    .map((pts) => ({ pts, my: pts.reduce((a, q) => a + q.y, 0) / pts.length }))
    .sort((a, b) => a.my - b.my)
    .map(({ pts }, i) => {
      const ltr = pts[0].x <= pts[pts.length - 1].x ? pts : [...pts].reverse();
      return { layer, points: i % 2 ? [...ltr].reverse() : ltr };
    });
}

const out = process.argv[2] ?? '.';
mkdirSync(out, { recursive: true });
const svgOpts = (colors) => ({
  strokeWidth: PEN_MM * PX,
  layerColors: colors,
  preserveLayerOrder: true,
  physicalWidth: `${SHEET_MM}mm`,
  physicalHeight: `${SHEET_MM}mm`,
});
const madder = threads(fams.madder, 'madder');
const indigo = threads(fams.indigo, 'indigo');
const write = (file, lines, colors) =>
  writeFileSync(join(out, file), toSVG({ lines, width: W, height: H, seed: SEED }, svgOpts(colors)));
write('artwork-layer-1-madder.svg', madder, { madder: INKS.madder });
write('artwork-layer-2-indigo.svg', indigo, { indigo: INKS.indigo });
write('artwork.svg', [...madder, ...indigo], INKS);

const len = (ls) => ls.reduce((a, l) => a + l.points.slice(1).reduce((s, q, i) =>
  s + Math.hypot(q.x - l.points[i].x, q.y - l.points[i].y), 0), 0) / PX / 1000;
console.log(`madder ${madder.length} threads, ${len(madder).toFixed(2)} m of line`);
console.log(`indigo ${indigo.length} threads, ${len(indigo).toFixed(2)} m of line`);
console.log(`lattice unit ${(k / PX).toFixed(2)} mm`);
```

Expected SHA-256 of the outputs:

```
dae32ef95e4c4364469d222433c0d9cf4293ebbc8469ba9f230fef3052cc0e61  artwork-layer-1-madder.svg
594e119285a8fb3600c17ae4b93e9a63469c80d7942d9253763746b3fff7cc01  artwork-layer-2-indigo.svg
3774ee8d6ef7dfc297b5887c153a630777fe6685ee3cb7766a421555ff175e5a  artwork.svg
```

## Wishes

- **A `paths` mark mode for the Arctic generator** (and an `arctic` CLI
  command): the non-intersecting lattice-path families (DR paths / height
  level lines) as first-class marks, one pen layer per family, with
  `--families n|s|ns|ew|all`. The domino-spine marks show *where* the
  tiling froze; the paths show *how it was forced*, and read as drawing.
- **All four families:** the E/W-flat families exist too (vertical
  threads). Four inks, four families, would make a full tartan — worth a
  future session once it's a supported mark.
- **Per-thread ink cycling** (e.g. every 10th thread in a third ink)
  without a scratch script, to count the threads visibly like a ruled
  ledger.
- An arctic **2-periodic / weighted** sampler: the two-periodic Aztec
  diamond has a third phase (a "gas" bubble inside the liquid), which
  would put a second, smaller circle of stillness inside this one.
