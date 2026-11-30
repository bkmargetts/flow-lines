# Thread Count

*A kilim runner for the arctic circle theorem — three medallions, the thread count doubling with each one.*

## Artist statement

Tile a diamond-shaped board with dominoes, choosing the tiling exactly at
random from the astronomically many possible. You'd expect the result to be
evenly random all over. It isn't. In 1998 Jockusch, Propp and Shor proved that
the four corners always freeze into orderly brick courses, the middle stays
random, and the line between them becomes a perfect circle as the board grows.
Nothing in the method says anything about a circle. It is called the **arctic
circle theorem**, and the repo's newest generator, `arctic`, draws it.

When I inked all four domino classes as short spines, horizontal dominoes as
horizontal strokes and vertical ones as vertical strokes, the drawing stopped
looking like a maths diagram and started looking like **cloth**. The frozen
corners became flat bands of weft and warp. The random middle became basket
weave. The diamond itself became the *göl* medallion of a flat-woven kilim. So
I followed the textile. Weft is indigo and warp is madder, the two oldest dyes
in the rug trade. Three medallions are stacked tip to tip down a runner, and
their colours alternate the way a weaver alternates them.

The idea that survived the cull is the **thread count**. The three medallions
are the same physical size, but their diamond order doubles going down the
runner: n = 20, 40, 80. At the top the weave is coarse and the circle is barely
there; you see a hand-scaled labyrinth of welded rules. In the middle the circle
starts to show. At the bottom it is sharp, a disc of fine chaos set in four
frozen fields. Read top to bottom, the runner shows a limit theorem converging,
told the way a weaver's sampler shows a move to finer yarn. No shading appears
anywhere in the code. Every tonal change on the sheet comes from combinatorics.

Discarded on the way: the single-class `dissolve` teardrop (handsome but too
close to earlier "solid mass dissolving" plates), a four-ink quatrefoil (busier
and less legible than two inks), white-and-gold `horizon` on black card (read as
yet another planet), and a two-medallion version at equal order (pleasant but
with nothing to say beyond the first medallion).

## Materials

- **Paper:** one sheet of A3 (297 × 420 mm) heavyweight cotton rag in a natural
  or ecru tone (≈ #ECE2CC). Hot-press or smooth surface, 250–300 gsm, e.g.
  Stonehenge *Natural* or Somerset Satin *Antique*. Fine lines need the smooth
  surface; the warm tone stands in for undyed wool.
- **Pen 1 — madder (warp):** Faber-Castell PITT Artist Pen **S (0.3 mm)**,
  *Venetian Red 190* (≈ #9B3A2E).
- **Pen 2 — indigo (weft):** Faber-Castell PITT Artist Pen **S (0.3 mm)**,
  *Indanthrene Blue 247* (≈ #27315A). Any lightfast pigment fineliner at
  0.25–0.3 mm in a deep madder red and a blackish indigo will do; keep both
  pens the same width.
- **Fringe:** unbleached cotton crochet or warp thread (≈ #E6DCC4), about
  8/4 weight. You need about 8 m.
- **Tools:** steel rule, soft pencil, clean water and a fine brush (for tearing),
  a 1 mm awl or pin vise, and a blunt tapestry needle.
- **Mounting:** a float mount on charcoal linen mountboard (≈ #3A3C3E) in a
  box frame with an internal depth of at least 25 mm, so the fringe hangs free.
  Hinge with two small Japanese-tissue T-hinges and wheat-starch paste.

## Process

1. **Tape down** the full A3 sheet, portrait, squared to the plotter axes.
   Don't trim it first: the plot is centred on the whole sheet.
2. **Plot `artwork-layer-1-madder.svg`** with the madder pen at 297 × 420 mm,
   portrait, with no extra margin or scaling (the SVG carries its physical
   size). This is the **warp**. On a loom the warp goes on first, and here it
   goes on first as well. About 9 m of line in 2,066 short strokes.
3. **Wait ~5 minutes** (pigment liners dry fast), then swap pens **without
   moving the sheet**.
4. **Plot `artwork-layer-2-indigo.svg`** with the indigo pen. This is the
   **weft**: about 9.5 m of line in 2,088 strokes. Warp and weft strokes never
   cross (dominoes don't overlap), so a little misregistration between the
   passes only shifts the weave slightly, as in real cloth, and never smears
   ink.
5. **Let it cure for 24 h**, then lift the sheet.
6. **Tear it down to a runner.** Pencil two light vertical lines 60.5 mm in
   from each long edge, leaving a 176 mm strip centred on the medallions (each
   medallion is 128 mm wide, so there are 24 mm of selvedge each side). Run a
   wet brush along each line, wait 30 s, then tear against the steel rule,
   pulling *away* from the drawing. The soft torn edge is the selvedge. Erase
   the pencil once it is dry.
7. **Fringe it.** On each short edge, 4 mm in from the paper edge, prick a row
   of 33 holes evenly spaced (~5.1 mm) from 6 mm to 170 mm across the strip.
   Through each hole, lark's-head a doubled 55 mm length of cotton thread, so every hole gives two ends (66 ends per edge, about the density
   shown in the preview). Trim the fringe to 22 ± 3 mm, uneven on purpose. If you like,
   knot neighbouring pairs into overhand knots 6 mm from the paper, as on a
   real kilim end.
8. **Float-mount** the runner on the charcoal board with the fringe hanging
   free top and bottom, and frame it.

## Plot settings

| | |
|---|---|
| Sheet (as plotted) | A3, 297 × 420 mm, portrait |
| Sheet (finished) | 176 × 420 mm torn runner + ~22 mm cotton fringe each end |
| Medallions | 3 × 128 mm diamonds, tip to tip, centred; 18 mm head and foot |
| Diamond orders | n = 20, 40, 80 (domino cell 3.2 / 1.6 / 0.8 mm) |
| Pens | 2, both 0.3 mm: madder first, then indigo |
| Line | ≈ 18.5 m total, 4,154 strokes, reordered with `orderPlot` (not chained, so every domino stays a discrete mark) |
| Wobble | 1.0 px (0.25 mm) hand-drawn wobble |

## Reproduction

Every SVG comes from the core `generateArctic` generator, which has no CLI
command yet. Save this script anywhere and run it **from the repo root** after
`pnpm install && pnpm build`:

```sh
node thread-count.mjs concept-brainstorming/2026-11-30-0611
```

It writes `artwork.svg` (both inks, for preview), `artwork-layer-1-madder.svg`
and `artwork-layer-2-indigo.svg` byte for byte. Seeds are **31, 32, 33** for
orders **20, 40, 80**.

```js
// Thread Count — three Aztec-diamond medallions stacked as a kilim runner,
// thread count doubling downward (n = 20, 40, 80). Run from the repo root
// after `pnpm install && pnpm build`:  node thread-count.mjs <outDir>
import { writeFileSync, mkdirSync } from 'node:fs';
import { resolve } from 'node:path';
const core = await import(resolve('packages/core/dist/index.js'));
const outDir = process.argv[2] ?? '.';
mkdirSync(outDir, { recursive: true });

const K = 4;                       // px per mm
const SHEET = { w: 297, h: 420 };  // A3 portrait, mm
const D = 128;                     // medallion width = height, mm
const ORDERS = [20, 40, 80];       // thread count doubles down the runner
const SEEDS = [31, 32, 33];
const WOBBLE = 1.0;                // px
const PEN_MM = 0.3;
const INK = { madder: '#9b3a2e', indigo: '#27315a' };

const W = SHEET.w * K, H = SHEET.h * K, d = D * K;
const x0 = (W - d) / 2, y0 = (H - 3 * d) / 2;
const lines = [];
ORDERS.forEach((order, i) => {
  const r = core.generateArctic({
    width: d, height: d, seed: SEEDS[i], order,
    marks: 'all', upright: false, wobble: WOBBLE, optimize: false,
  });
  for (const l of r.lines) {
    const horizontal = l.layer === 'domino-n' || l.layer === 'domino-s';
    // Kilim colour alternation: medallions 1 & 3 weave indigo across / madder
    // down; medallion 2 swaps them.
    const layer = horizontal !== (i % 2 === 1) ? 'indigo' : 'madder';
    lines.push({ layer, points: l.points.map((p) => ({ x: p.x + x0, y: p.y + y0 + i * d })) });
  }
});
const res = core.orderPlot({ lines, width: W, height: H, seed: SEEDS[0] });
const common = { strokeWidth: PEN_MM * K, physicalWidth: `${SHEET.w}mm`, physicalHeight: `${SHEET.h}mm` };
writeFileSync(`${outDir}/artwork.svg`, core.toSVG(res, { ...common, layerColors: INK }));
const order = { madder: 1, indigo: 2 };
for (const { layer, svg } of core.toSVGLayers(res, common)) {
  writeFileSync(`${outDir}/artwork-layer-${order[layer]}-${layer}.svg`, svg);
}
let len = 0; const n = {};
for (const l of res.lines) { n[l.layer] = (n[l.layer] ?? 0) + 1; for (let i = 1; i < l.points.length; i++) len += Math.hypot(l.points[i].x - l.points[i - 1].x, l.points[i].y - l.points[i - 1].y); }
console.log(JSON.stringify(n), `ink ${(len / K / 1000).toFixed(1)} m`);
```

`preview.png` is not a plot file. It shows the vision: the plotted sheet torn
down to the 176 mm runner, fringed, and float-mounted on charcoal. It was made
from `artwork.svg` with the wrapper below, then
`node scripts/svg-to-png.mjs mount.svg preview.png --width 1100`:

```js
// Preview only: the plotted A3 torn down to a 176 mm runner, cotton fringe, float-mounted.
import { readFileSync, writeFileSync } from 'node:fs';
const [inp, out] = process.argv.slice(2);
const art = readFileSync(inp, 'utf8').replace(/<\?xml[^>]*>\s*/, '');
const inner = art.replace(/^<svg[^>]*>/, '').replace(/<\/svg>\s*$/, '');
const K = 4, CW = 330 * K, CH = 540 * K;
const SX0 = 60.5, SW = 176, SH = 420;
const ox = (CW - SW * K) / 2, oy = (CH - SH * K) / 2;
let s = 7; const rnd = () => ((s = (s * 1103515245 + 12345) % 2147483648) / 2147483648);
// torn long edges
const pts = [];
for (let y = 0; y <= SH; y += 2) pts.push([ox + (rnd() - 0.5) * 2.2, oy + y * K]);
for (let y = SH; y >= 0; y -= 2) pts.push([ox + SW * K + (rnd() - 0.5) * 2.2, oy + y * K]);
const poly = pts.map(p => p.join(',')).join(' ');
let fringe = '';
for (const [y0, dir] of [[oy, -1], [oy + SH * K, 1]]) {
  for (let x = 6; x <= SW - 6; x += 2.6) {
    const len = (20 + rnd() * 5) * K, X = ox + x * K, dx = (rnd() - 0.5) * 6;
    fringe += `<path d="M${X},${y0} q${dx / 2},${dir * len / 2} ${dx},${dir * len}" stroke="#e6dcc4" stroke-width="2.4" fill="none" stroke-linecap="round"/>`;
  }
}
writeFileSync(out, `<svg xmlns="http://www.w3.org/2000/svg" width="${CW}" height="${CH}" viewBox="0 0 ${CW} ${CH}">
<rect width="${CW}" height="${CH}" fill="#3a3c3e"/>
<polygon points="${poly}" transform="translate(10,14)" fill="#000" opacity="0.35"/>
${fringe}
<polygon points="${poly}" fill="#ece2cc"/>
<svg x="${ox}" y="${oy}" width="${SW * K}" height="${SH * K}" viewBox="${SX0 * K} 0 ${SW * K} ${SH * K}">${inner}</svg>
</svg>`);
```

## Wishes

- **An `arctic` CLI command** (`--order`, `--marks`, `--upright`,
  `--split-layers`) so pieces like this don't need a scratch script.
- **Per-class layer remapping** in the generator, e.g. `layerMap: { n: 'weft',
  s: 'weft', e: 'warp', w: 'warp' }`, so two-ink weaves come out without
  post-processing.
- **A "medallion repeat" compositor in `stack`**: N copies of one generator
  along an axis, with per-copy seed/order and ink swaps. It is the textile
  repeat, and would suit `lapidary`, `marbling` and `harmonograph` as well.
- **Other random-tiling ensembles.** Lozenge tilings of a hexagon (the plane
  partition "arctic circle" is an ellipse, and three classes give three
  inks), and the Aztec diamond with **biased weights**, where the frozen
  boundary deforms from a circle into an ellipse. A runner whose medallions
  drift from circle to ellipse would be the natural sequel.
