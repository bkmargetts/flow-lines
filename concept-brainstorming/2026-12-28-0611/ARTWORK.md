# Next Size Up

*Two pens on slate-blue paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> It fitted last winter. Now the cuffs stop halfway up the arm, so somebody has
> found the end, and pulled.
>
> Nothing is wrong with the wool. It will be a jumper again by February, one
> size up. For now it is neither: a sleeve and a half at one end, a few rows
> of ribbing at the other, and between them a length of yarn that still
> remembers every stitch it used to be.

Knitting is one line, and so is this. The pen goes down at the loose end by the
old cuff, works 116 rows and about 3,000 stitches, runs out through the
unravelling sleeve, wanders down the page, and works the 15 rows on the needles
backwards to the loose end of the new piece. It lifts once, 39.7 metres later.

The old jumper is worked sideways, from one cuff towards the other, which is a
real way to knit one. That is what lets a single thread make the whole of it.

There is no shading. Where a fold looks deep or a rib looks solid, the stitches
have been pulled closer together. All the tone is tension, as it is in cloth.

**Why this one survived.** You can read it from across a room, and the idea and
the machine are the same thing: a plotter dragging one line across a sheet is
already nearly knitting. My favourite part is the loose yarn, kinked tightly
where it has just come out of the sleeve and almost straight by the time it
reaches the needles.

**What was thrown away.** The first jumper had hard bars at its seams. The
second had folds that gave it a chest and stomach. I also tried it in red,
bottle green, navy, rust and white. Mustard on slate was the one that looked
like a child's jumper.

## Materials

| | Colour | Suggested product | Line |
|---|---|---|---|
| Paper | dark slate blue, about `#2f3b45` | any smooth 160-250 gsm coloured card in that shade, cut to 297 × 420 mm | |
| Pen 1, needles | silver-grey `#b4bbc0` | silver gel pen | 0.4 mm |
| Pen 2, wool | mustard `#e8b23a` | opaque yellow-ochre gel pen, or a 0.7 mm acrylic paint marker | 0.5 mm |

The hex values are targets, so hold the real sheet against the preview. The
stitches are only about 3 mm wide. With a 0.7 mm marker they will close up a
little and look woollier. Don't go wider than that.

**An easier pairing.** If no opaque yellow you own will run for 40 metres, plot
the same files in a bottle-green `#1f4f46` pigment fineliner on bone paper
`#ece7dc`, with mid grey for the needles.

## Process

1. Cut the paper to 297 × 420 mm and tape down all four corners. It must not
   move until both pens are done.
2. On an offcut, draw a tight scribble about a metre long with the yellow pen.
   It must not skip or tear the surface. Start the real plot with a new pen.
3. **Pen 1, needles, 0.4 mm:** plot `artwork-layer-1-needles.svg`. It is broken
   wherever wool will cross it, so the needle sits inside the stitches.
4. Leave it taped down for 30 minutes.
5. **Pen 2, wool, 0.5 mm:** without moving the paper or the origin, plot
   `artwork-layer-2-wool.svg`. It is one path. Run it slowly, and turn off any
   path splitting, sorting or automatic pen lifts in your plotter software.
6. If the pen skips, let the plot carry on. You have dropped a stitch. When the
   ink is dry, darn it by hand with the same pen.
7. Leave it flat overnight. The ribs are several passes deep and dry last.

**Presentation.** Float-mount on off-white board in a plain pale wood frame, with
a spacer to hold the glass off the ink.

## Plot settings

- A3 portrait, 297 × 420 mm, at 100 % scale. Margins are already in the files.
- `artwork-layer-1-needles.svg`: 79 strokes, 1.1 m drawn.
- `artwork-layer-2-wool.svg`: **1 stroke, 39.7 m drawn.**
- The wool stays at least 20 mm from every edge.
- `artwork-composite.svg` is for looking at, not for plotting.
- It has not been test-plotted. The folds and ribs are the places to watch for
  wet ink.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script
below as `make.mjs` anywhere and run:

```sh
node make.mjs . out          # seed 28
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1800
```

No repo code is changed. The stitches are drawn in the script; the core package
supplies the noise and the SVG export.

```js
// node make.mjs <repoRoot> <outDir>
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { createNoise, toSVG } = await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

// ---- sheet, all in mm ----------------------------------------------------
const W = 297, H = 420, S = 4, SEED = 28;       // S: px per mm in the SVG
const nz = createNoise(SEED), N = (x, y) => nz.noise2D(x, y);
const clamp = (v, a = 0, b = 1) => Math.max(a, Math.min(b, v));
const smooth = (a, b, v) => { const t = clamp((v - a) / (b - a)); return t * t * (3 - 2 * t); };
const TAU = Math.PI * 2;
const wool = [];                                // the one line
const needles = [];

// Catmull-Rom through points, returned as an evenly stepped polyline
const spline = (P, step = 0.25) => {
  const raw = [];
  for (let i = 0; i < P.length - 1; i++) {
    const [a, b, c, d] = [P[Math.max(0, i - 1)], P[i], P[i + 1], P[Math.min(P.length - 1, i + 2)]];
    for (let k = 0; k < 60; k++) {
      const t = k / 60, f = (j) => 0.5 * (2 * b[j] + (c[j] - a[j]) * t + (2 * a[j] - 5 * b[j] + 4 * c[j] - d[j]) * t * t + (3 * b[j] - a[j] - 3 * c[j] + d[j]) * t ** 3);
      raw.push([f(0), f(1)]);
    }
  }
  raw.push(P[P.length - 1]);
  const o = [raw[0]]; let carry = 0;
  for (let i = 1; i < raw.length; i++) {
    const [a, b] = [raw[i - 1], raw[i]], L = Math.hypot(b[0] - a[0], b[1] - a[1]); let at = step - carry;
    while (at <= L) { o.push([a[0] + ((b[0] - a[0]) * at) / L, a[1] + ((b[1] - a[1]) * at) / L]); at += step; }
    carry = L - (at - step);
  }
  return o;
};
const along = (poly) => (t) => { const q = clamp(t) * (poly.length - 1), i = Math.min(poly.length - 2, Math.floor(q)), f = q - i;
  return [poly[i][0] + (poly[i + 1][0] - poly[i][0]) * f, poly[i][1] + (poly[i + 1][1] - poly[i][1]) * f]; };

// ---- knitting ------------------------------------------------------------
// Every stitch is one period of the plain-knit loop, worked in fabric space
// (course, wale) and then laid on the page by F. Tone is only ever tension.
const REACH = 0.86, WAIST = 0.21;               // loop height in rows, neck pinch in stitches
const knitRow = (F, i, n, dir, from = 0, to = 1) => {
  const K = 22, pts = [], a = Math.round(from * n * K), b = Math.round(to * n * K);
  for (let k = a; k <= b; k++) {
    const u = k / K, th = TAU * u, w = dir > 0 ? u : n - u;
    const e = smooth(0, 0.5, u) * smooth(0, 0.5, n - u);           // calm the selvedge
    pts.push(F(i + 0.5 - REACH * Math.cos(th), (w + dir * WAIST * Math.sin(2 * th) * e) / n, n));
  }
  return pts;
};

// ---- the old jumper, knitted sideways from one cuff to the other ----------
const X0 = 88, X1 = 209, SH = 46, HEM = 186, PIT = 96, ROW = 2.35, ST = 3.15;
const CX = (X0 + X1) / 2, NECK = 23;
const sleeveTop = along(spline([[33, 153], [40, 113], [60, 70], [X0, SH + 3]]));
const sleeveBot = along(spline([[57, 160], [66, 136], [76, 111], [X0, PIT]]));
const mirror = (f) => (t) => { const [x, y] = f(t); return [2 * CX - x, y]; };
const N1 = 45, N2 = 2 * Math.round((X1 - X0) / ROW / 2), N3 = 45, KEPT = 19;
const shoulder = (x) => {
  const d = Math.abs(x - CX), line = SH - 6 + 9 * (d / ((X1 - X0) / 2)) ** 1.4;
  return d < NECK ? line + 21 * (1 - (d / NECK) ** 2.6) : line;
};
// [top, bottom] of the cloth at course s; sleeves carry on straight past their ends
const sleeveEdge = (f, t) => { const p = f(t); if (t <= 1 && t >= 0) return p; const e = t > 1 ? 1 : 0, q = f(e), r = f(e ? 0.97 : 0.03), k = (e ? t - 1 : -t) / 0.03;
  return [q[0] + (q[0] - r[0]) * k, q[1] + (q[1] - r[1]) * k]; };
const edges = (s, part) => {
  if (part !== 1) {                             // under the arm the cloth is shorter, so its courses lag
    const t = part ? 1 - (s - N1 - N2) / N3 : s / N1, f = part ? mirror : (g) => g, lag = (p) => (t < 1 && t > 0 ? 1 - (1 - t) ** p : t);
    return [sleeveEdge(f(sleeveTop), lag(0.88)), sleeveEdge(f(sleeveBot), lag(1.3))];
  }
  const x = X0 + ((X1 - X0) * (s - N1)) / N2; return [[x, shoulder(x)], [x, HEM + 1.6 * N(x * 0.03, 7)]];
};
const partOf = (i) => (i < N1 ? 0 : i < N1 + N2 ? 1 : 2);
// Folds: each one gathers the cloth towards a line, so its courses crowd and darken.
// [x0, y0, x1, y1, half width, pull]
const FOLDS = [
  [92, 101, 112, 182, 6, 4.2], [106, 58, 124, 128, 7, 3.6], [206, 99, 172, 172, 6.5, 4.6], [190, 54, 184, 104, 6, 3.4],
  [139, 192, 143, 118, 7, 4.2], [161, 192, 158, 150, 5, 3.2], [195, 192, 197, 150, 5.5, 3.6], [122, 192, 118, 166, 4.5, 2.6],
  [37, 120, 74, 107, 4.4, 3.0], [36, 134, 66, 129, 4, 2.6], [46, 98, 82, 92, 4.6, 2.8], [250, 92, 219, 95, 4.6, 3.0], [240, 76, 216, 84, 4, 2.2],
];
const drape = ([x, y]) => {
  let dx = 1.5 * N(x * 0.022 + 3, y * 0.012) + 0.8 * N(x * 0.05 + y * 0.018, y * 0.02 - x * 0.01 + 40), dy = 1.4 * N(x * 0.02 + 70, y * 0.026) + 0.6 * N(x * 0.06, y * 0.06 + 90);
  for (const [ax, ay, bx, by, w, pull] of FOLDS) {
    const L = Math.hypot(bx - ax, by - ay), ux = (bx - ax) / L, uy = (by - ay) / L, t = ((x - ax) * ux + (y - ay) * uy) / L;
    const bend = 2.5 * Math.sin(t * 2.6 + ax), d = (x - ax) * -uy + (y - ay) * ux - bend;
    const f = -pull * (d / w) * Math.exp(-((d / w) ** 2) / 2) * smooth(-0.15, 0.1, t) * (1 - smooth(0.45, 1.1, t));
    dx += -uy * f; dy += ux * f;
  }
  return [x + dx, y + dy];
};
const rib = (m) => Math.sin((m * TAU) / 4);      // stitches or courses gathering in pairs
const Fold = (part, i) => {
  const [tc, bc] = edges(i + 0.5, part), LR = Math.hypot(tc[0] - bc[0], tc[1] - bc[1]);
  return (s, v, n) => {
    let q = s, w = v;
    if (part === 1) {                           // hem and neckband
      const hem = 1 - smooth(10, 12.5, v * LR), nk = Math.abs(tc[0] - CX) < NECK + 2 ? 1 - smooth(5, 7, (1 - v) * LR) : 0;
      q += Math.max(hem, nk) * 0.6 * rib(s);
      const [t, b] = edges(q, 1), up = smooth(0.55, 1, v), h = v * LR + (b[1] - t[1] - LR) * up;   // true to the hem below, to the neckline above
      const band = nk * 0.5 * smooth(0.97, 1, v);
      return drape([b[0], b[1] - h + band]);
    }
    const e = part ? N1 + N2 + N3 - s : s;
    w += ((1 - smooth(6.5, 8.5, e)) * 0.62 * rib(v * n + 1)) / n;
    const nar = 0.16 * (1 - smooth(4.5, 15, e)); w = nar + w * (1 - 2 * nar);
    const [t, b] = edges(q, part);
    return drape([b[0] + (t[0] - b[0]) * w, b[1] + (t[1] - b[1]) * w]);
  };
};
const last = N1 + N2 + KEPT; let dir = 1;
{ const c = Fold(0, 0)(0.5 - REACH, 0, 10); wool.push(...spline([[76, 192], [68, 187], [65, 178], [69, 170], [63, 163], [c[0] + 3, c[1] + 3], c]).slice(0, -1)); } // cast-on tail
for (let i = 0; i < last; i++) {
  const part = partOf(i), [t, b] = edges(i + 0.5, part), n = Math.max(5, Math.round(Math.hypot(t[0] - b[0], t[1] - b[1]) / ST));
  wool.push(...knitRow(Fold(part, i), i, n, dir, 0, i === last - 1 ? 0.5 : 1)); dir = -dir;
}

// ---- the next one, a size up, already on the needles -----------------------
const NX0 = 62, NX1 = 136, NTOP = 338, NR = 15, NN = 24, NROW = 2.45, TILT = 0.05, NC = 99;
const Fnew = (s, v, n) => {
  const g = smooth(NR + 0.4, NR - 3, s), w = v + (0.6 * g * rib(v * n + 0.5)) / n;   // the needle holds the stitches evenly
  const nar = 0.045 * (1 - g), u = nar + w * (1 - 2 * nar), x = NX0 + (NX1 - NX0) * u;
  const y = NTOP + (NR - s) * NROW, p = 1.1 * N(x * 0.04, y * 0.05 + 20);
  return [x + p * g, y + 0.8 * g * N(x * 0.03 + 50, y * 0.03) - (x - NC) * TILT];
};

// ---- the yarn between them, still remembering its stitches ------------------
const A = wool[wool.length - 1], Bp = Fnew(NR - 0.5 - REACH, 1, NN);
const path = spline([A, [A[0] + 8, A[1] + 11], [260, 150], [270, 186], [262, 216], [236, 234], [201, 243], [183, 263], [203, 283], [238, 274], [250, 246], [237, 215], [200, 204], [150, 207],
  [92, 212], [49, 231], [33, 262], [54, 290], [92, 289], [113, 265], [101, 242], [77, 245], [71, 270], [98, 293], [143, 298], [186, 295], [220, 304], [226, 323], [203, 334], [170, 326], [150, 325], Bp], 0.12);
let ph = Math.PI;
path.forEach((p, i) => {
  const q = path[Math.min(path.length - 1, i + 1)], o = path[Math.max(0, i - 1)], L = Math.hypot(q[0] - o[0], q[1] - o[1]) || 1;
  const tx = (q[0] - o[0]) / L, ty = (q[1] - o[1]) / L, t = i / path.length;
  const wave = 3.0 + 1.9 * t + 1.1 * N(i * 0.012, 3) + 0.5 * N(i * 0.05, 8); ph += (TAU * 0.12) / Math.max(1.9, wave);
  const slack = 1 + 0.45 * N(i * 0.007, 11) + 0.35 * N(i * 0.03, 17);
  const amp = (1.7 * (1 - t) ** 0.75 + 0.22) * Math.max(0.25, slack) * smooth(0, 40, i) * smooth(0, 120, path.length - i);
  const al = 0.45 * amp * Math.sin(2 * ph), wob = 0.9 * N(i * 0.02, 29) * smooth(0, 90, i) * smooth(0, 120, path.length - i), a = amp * Math.cos(ph) + wob;
  wool.push([p[0] - ty * a + tx * al, p[1] + tx * a + ty * al]);
});
dir = -1;
for (let i = NR - 1; i >= 0; i--) { wool.push(...knitRow(Fnew, i, NN, dir)); dir = -dir; }
const E = wool[wool.length - 1], ed = dir > 0 ? -1 : 1;
wool.push(...spline([E, [E[0] - ed * 3, E[1] + 7], [E[0] + ed * 3, E[1] + 13], [E[0] - ed * 4, E[1] + 22]]).slice(1));

// ---- needles, behind whatever wool crosses them -----------------------------
const cell = 1, grid = new Map();
for (const p of wool) { const k = `${Math.floor(p[0] / cell)},${Math.floor(p[1] / cell)}`; (grid.get(k) ?? grid.set(k, []).get(k)).push(p); }
const nearWool = ([x, y], r) => { for (let i = -1; i <= 1; i++) for (let j = -1; j <= 1; j++) for (const p of grid.get(`${Math.floor(x / cell) + i},${Math.floor(y / cell) + j}`) ?? []) if (Math.hypot(p[0] - x, p[1] - y) < r) return true; return false; };
const needle = (x0, y0, x1, y1, r, hidden = () => false) => { // knob at 0, point at 1
  const L = Math.hypot(x1 - x0, y1 - y0), c = (x1 - x0) / L, s = (y1 - y0) / L, P = (u, v) => [x0 + c * u - s * v, y0 + s * u + c * v];
  const draw = (pts) => { let cur = []; const flush = () => { if (cur.length > 5) needles.push(cur); cur = []; };
    for (const p of pts) if (nearWool(p, 0.46) || hidden(p)) flush(); else cur.push(p); flush(); };
  const line = (v, a, b) => { const o = []; for (let u = a; u <= b; u += 0.12) o.push(P(u, v * Math.sqrt(clamp((L - u) / 11)))); return o; };
  for (const sg of [-1, 1]) for (const k of [1, 0.82]) draw(line(sg * r * k, 2.9, L));
  draw(line(r * 0.42, 6, L - 8)); draw(line(r * 0.12, 9, L * 0.62));
  for (const k of [3.3, 3.05]) draw(Array.from({ length: 161 }, (_, i) => P(k * Math.cos((i / 160) * TAU), k * Math.sin((i / 160) * TAU))));
  for (let k = 0; k < 6; k++) { const v = 0.5 + k * 0.42, h = Math.sqrt(3 ** 2 - v * v) * 0.86; draw(Array.from({ length: 41 }, (_, i) => P(-h + (2 * h * i) / 40, v))); }
};
const NEEDLE = 1.75, ny = (x) => NTOP + 1.15 - (x - NC) * TILT;
const onFirst = ([x, y]) => x < 160 && Math.abs(y - ny(x)) < NEEDLE + 0.5;
needle(26, ny(26), 163, ny(163), NEEDLE);
needle(236, 382, 122, 328, NEEDLE, onFirst);

// ---- write -------------------------------------------------------------------
const px = (pts) => pts.map(([x, y]) => ({ x: x * S, y: y * S }));
const page = { width: W * S, height: H * S };
const INK = { needles: '#b4bbc0', wool: '#e8b23a' }, PEN = { needles: 0.4 * S, wool: 0.5 * S };
const layers = { needles: needles.map((p) => ({ layer: 'needles', points: px(p) })), wool: [{ layer: 'wool', points: px(wool) }] };
const svg = (lines, bg) => toSVG({ ...page, lines }, { physicalWidth: `${W}mm`, physicalHeight: `${H}mm`, precision: 2, includeBackground: !!bg, backgroundColor: bg,
  layerColors: INK, layerWidths: PEN, preserveLayerOrder: true });
writeFileSync(join(out, 'artwork-layer-2-wool.svg'), svg(layers.wool));
writeFileSync(join(out, 'artwork-layer-1-needles.svg'), svg(layers.needles));
writeFileSync(join(out, 'artwork-composite.svg'), svg([...layers.needles, ...layers.wool], '#2f3b45'));
const len = wool.slice(1).reduce((a, p, i) => a + Math.hypot(p[0] - wool[i][0], p[1] - wool[i][1]), 0) / 1000;
const stitches = (() => { let n = 0; for (let i = 0; i < last; i++) { const [t, b] = edges(i + 0.5, partOf(i)); n += Math.max(5, Math.round(Math.hypot(t[0] - b[0], t[1] - b[1]) / ST)); } return n; })();
const nl = needles.reduce((a, l) => a + l.slice(1).reduce((q, p, i) => q + Math.hypot(p[0] - l[i][0], p[1] - l[i][1]), 0), 0) / 1000;
console.log('old stitches ~', stitches, 'new', NR * NN, 'rows', last, '; needles', needles.length, 'strokes', nl.toFixed(2), 'm');
const jump = Math.max(...wool.slice(1).map((p, i) => Math.hypot(p[0] - wool[i][0], p[1] - wool[i][1])));
console.log('wool', len.toFixed(2), 'm, points', wool.length, 'longest step', jump.toFixed(2), 'mm; x', Math.min(...wool.map((p) => p[0])).toFixed(1), Math.max(...wool.map((p) => p[0])).toFixed(1), 'y', Math.min(...wool.map((p) => p[1])).toFixed(1), Math.max(...wool.map((p) => p[1])).toFixed(1));
```

## Wishes

- A `knit` generator: any outline filled with plain-knit rows as one continuous
  path, with folds and ribbing as tension controls.
