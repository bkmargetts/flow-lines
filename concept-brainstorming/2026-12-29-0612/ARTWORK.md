# First One In

*Three pens over one flat coat of turquoise acrylic, on white paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> The pool opens at half past six. Nobody has touched the water since last night,
> and every line on the bottom is still straight.
>
> One towel. One pair of flip-flops. Behind block 4, somebody has just ruined it.

Six lanes are painted on the floor of a pool, all to the same drawing. You can
tell which one has been swum in because its black line no longer looks like a
line. Next door it only shivers. By the far lanes, the news has not arrived.

**Why this one survived.** From across a room it is five straight bars and a
wriggling one, and you understand it before you have found the swimmer. Then
there is the red cap, and last of all the towel. It also suits the machine: a
plotter's natural line is dead straight, and here that means *still water*.

**What was thrown away.** Red lane ropes, which fought with the red cap. Rope
shadows, which looked like stitching. A white cut-out of a swimmer with no
trunks. Wakes strong enough to tie the tiles in knots. I compared eight versions
of the wake side by side and kept a gentler one, where the black line stays in
one piece.

## Materials

| | Colour | Suggested product | Line |
|---|---|---|---|
| Paper | warm white `#f7f5ef` | hot-press watercolour paper, 300 gsm, cut to 297 × 420 mm | |
| Water | flat turquoise `#3fa9b8` | matt acrylic, mixed to match: turquoise, a little white, a touch of grey | one 210 × 350 mm rectangle |
| Pen 1 | navy `#14264a` | pigment fineliner or fine acrylic marker | 0.3 mm |
| Pen 2 | white `#ffffff` | Sakura Gelly Roll white, or another opaque white pen of similar width | 0.4 mm |
| Pen 3 | poppy red `#d8372a` | opaque gel or fine acrylic marker | 0.4 mm |

Also: a pencil, low-tack masking tape and a small foam roller. Use acrylic, not
gouache: gouache re-wets under a pen and will muddy the white.

## Process

1. Cut the paper to size and tape it down flat. **It stays taped to the plotter
   until the last pen is done**, painting included, so all layers line up.
2. With a sharp pencil in the pen holder, plot
   `artwork-layer-0-pencil-corners.svg`. It draws four corners.
3. Mask outside the corners with low-tack tape, inner edges exactly on the pencil
   lines. Cover the rest of the paper and the machine's rails.
4. Roll on two thin coats of turquoise. Let the first dry for 30 minutes. Keep it
   flat and even: the drawing supplies all the movement.
5. Peel the tape while the second coat is slightly damp, then leave the sheet for
   at least two hours, ideally overnight. If it has cockled, wait until it is
   flat again.
6. On a painted offcut, test all three pens. The white must cover in one pass and
   start at first touch.
7. **Navy, 0.3 mm:** `artwork-layer-1-navy.svg`. The double outline covers the
   pencil and the paint edge. Wait 30 minutes.
8. **White, 0.4 mm:** `artwork-layer-2-white.svg`. Plot slowly. It crosses the
   navy in the swimmer's shadow and in a few folds of the wake, so it goes on top.
   Wait an hour.
9. **Red, 0.4 mm:** `artwork-layer-3-red.svg`. Cap, towel and flip-flop straps.
10. Leave flat overnight before framing. White gel smears for hours.

**Presentation.** Float-mount with a slim white frame and a spacer to keep the
glass off the ink. Hang it upright, with the towel at the bottom.

## Plot settings

- A3 portrait, 297 × 420 mm, at 100 % scale. Margins are already in the files.
- Navy: 595 strokes, 24.2 m drawn. White: 5,413 strokes, 36.1 m. Red: 50 strokes, 0.4 m.
- Nearest ink to any edge: about 17 mm.
- `artwork-composite.svg` is for looking at, not plotting; its turquoise
  rectangle is the paint.
- It has not been test-plotted, and the paint and pens have not been tried together.

## A note on the water

The scale is 14 mm to the metre: a 25 m pool with six 2.5 m lanes. The wake is
calculated. Each arm stroke and each 10 cm of travel makes a small dent, and
the dents spread by the deep-water wave equation, bouncing off the ropes of lane 4.
The tiles and black lines are then shifted by the slope of the surface above them,
which is roughly what refraction does.

Four things are cheated. The strength is set by eye and grows with distance behind
the swimmer, where a real wake would fade. Each rope passes a fixed 30 % of the
wave. The swimmer's shadow is distorted less than the floor, so it still reads as
a person. And the swimmer is drawn a third over life size.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script below
as `make.mjs` anywhere and run:

```sh
node make.mjs . out          # refraction 0.6, seed 41
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1800
```

No repo code is changed. The composition is drawn in the script; the core package
supplies the stroke ordering and SVG export.

```js
// node make.mjs <repoRoot> <outDir> [refraction] [seed]
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { orderPlot, toSVG } = await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

// ---- sheet in mm, pool in metres ------------------------------------------
const W = 297, H = 420, S = 10, SEED = +(process.argv[5] ?? 41);       // S: px per mm in the SVG
let s = SEED;
const R = () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296;
const rr = (a, b) => a + (b - a) * R();
const clamp = (v, a = 0, b = 1) => Math.max(a, Math.min(b, v));
const K = 14, PW = 15, PL = 25, LW = 2.5;       // mm per metre; pool; lane width
const X0 = (W - PW * K) / 2, Y0 = 22;           // top left corner of the water
const mm = ([x, y]) => [X0 + x * K, Y0 + y * K];
const L0 = 3 * LW, L1 = 4 * LW;                 // the lane in use
const LCX = (L0 + L1) / 2;
const HEAD = 6.6, SPEED = 1.25;                 // head is this far from the far wall; m/s
const ink = { white: [], navy: [], red: [] };
const push = (c, pts) => { if (pts.length > 1) ink[c].push({ layer: c, points: pts.map(([x, y]) => ({ x: x * S, y: y * S })) }); };

// ---- the water: linear deep-water waves in a box, summed mode by mode ------
// Each push of the body or arms is a small dent; every mode then rings at
// w = sqrt(g k), so the pattern disperses the way a real wake does.
const DENT = 0.2;
const dents = [];                               // x, y, age (s), weight, radius (m)
for (let y = PL - 1.2; y > HEAD + 0.3; y -= 0.1) dents.push([LCX + 0.03 * Math.sin(y * 7), y, (y - HEAD) / SPEED, 0.6, DENT]);
for (let y = PL - 1.6, k = 0; y > HEAD + 0.5; y -= 0.82, k++) dents.push([LCX + (k % 2 ? 0.42 : -0.42) + rr(-0.06, 0.06), y + rr(-0.1, 0.1), (y - HEAD) / SPEED, 2.6, DENT]);
const DG = 0.03125;                                // field sample, m
function slopes(x0, w) {                        // gradient of the surface in a box of width w
  const nx = Math.round(w / DG) + 1, ny = Math.round(PL / DG) + 1;
  const M = Math.round(w * 9), NN = Math.round(PL * 9);
  const gx = new Float64Array(nx * ny), gy = new Float64Array(nx * ny);
  const cy = [], sy = [];
  for (let n = 0; n <= NN; n++) { const q = (Math.PI * n) / PL; cy.push(Float64Array.from({ length: ny }, (_, j) => Math.cos(q * j * DG))); sy.push(Float64Array.from({ length: ny }, (_, j) => Math.sin(q * j * DG))); }
  const dy = dents.map((d) => Float64Array.from({ length: NN + 1 }, (_, n) => Math.cos((Math.PI * n * d[1]) / PL)));
  for (let m = 0; m <= M; m++) {
    const p = (Math.PI * m) / w, a = new Float64Array(ny), b = new Float64Array(ny);
    const dx = dents.map((d) => Math.cos(p * (d[0] - x0)));
    for (let n = 0; n <= NN; n++) {
      if (!m && !n) continue;
      const q = (Math.PI * n) / PL, k2 = p * p + q * q, om = Math.sqrt(9.81 * Math.sqrt(k2));
      let c = 0;
      for (let i = 0; i < dents.length; i++) { const d = dents[i]; c += d[3] * d[4] ** 2 * dx[i] * dy[i][n] * Math.exp(-k2 * (d[4] ** 2 / 2 + 0.0009 * d[2])) * Math.cos(om * d[2]); }
      c *= ((m ? 2 : 1) * (n ? 2 : 1)) / (w * PL);
      if (Math.abs(c) < 1e-9) continue;
      const u = cy[n], v = sy[n]; for (let j = 0; j < ny; j++) { a[j] += c * u[j]; b[j] -= c * q * v[j]; }
    }
    for (let i = 0; i < nx; i++) { const ca = Math.cos(p * i * DG), sa = -p * Math.sin(p * i * DG); for (let j = 0; j < ny; j++) { gx[j * nx + i] += sa * a[j]; gy[j * nx + i] += ca * b[j]; } }
  }
  return (x, y) => {
    const u = clamp((x - x0) / DG, 0, nx - 1.001), v = clamp(y / DG, 0, ny - 1.001), i = u | 0, j = v | 0, f = u - i, g = v - j;
    const s4 = (A) => (A[j * nx + i] * (1 - f) + A[j * nx + i + 1] * f) * (1 - g) + (A[(j + 1) * nx + i] * (1 - f) + A[(j + 1) * nx + i + 1] * f) * g;
    return [s4(gx), s4(gy)];
  };
}
const REFR = +(process.argv[4] ?? 0.6), ROPE = 0.3;                 // refraction strength (m), share of a wave a rope lets through
const inLane = slopes(L0, LW), wide = slopes(0, PW);
const disp = (x, y) => {                        // how far the floor appears to move
  const lane = Math.floor(clamp(x, 0, PW - 1e-6) / LW), hops = Math.abs(lane - 3);
  const [a, b] = hops ? wide(x, y) : inLane(x, y), k = REFR * ROPE ** hops * (0.62 + 0.75 * clamp((y - HEAD) / 15));
  const m = k * Math.hypot(a, b), lim = 0.3, q = m > 1e-9 ? (lim * Math.tanh(m / lim)) / m : 1;
  return [k * a * q, k * b * q];
};
const see = (x, y) => { const [a, b] = disp(x, y); return [x + a, y + b]; };

// ---- the swimmer, seen from above, in metres (origin: head, up the page) ---
const curve = (pts, n = 10) => pts.flatMap((_, i) => { const L = pts.length, [a, b, c, d] = [-1, 0, 1, 2].map((k) => pts[(i + k + L) % L]);
  return Array.from({ length: n }, (_, j) => { const t = j / n; return [0, 1].map((q) => 0.5 * (2 * b[q] + (c[q] - a[q]) * t + (2 * a[q] - 5 * b[q] + 4 * c[q] - d[q]) * t * t + (3 * b[q] - a[q] - 3 * c[q] + d[q]) * t ** 3)); }); });
const G = 1.32;                                 // drawn a little over life size, or the cap vanishes
const at = (p) => p.map(([x, y]) => [LCX + x * G, HEAD + y * G]);
const limb = (pts) => {                         // tapered limb through [x, y, half width]
  const c = []; for (let i = 0; i + 1 < pts.length; i++) for (let j = 0; j < 8; j++) { const t = j / 8; c.push(pts[i].map((v, q) => v + (pts[i + 1][q] - v) * t)); } c.push(pts.at(-1));
  for (let k = 0; k < 6; k++) for (let i = 1; i + 1 < c.length; i++) c[i] = c[i].map((v, q) => (c[i - 1][q] + 2 * v + c[i + 1][q]) / 4);
  const dir = (i) => { const a = c[Math.max(0, i - 1)], b = c[Math.min(c.length - 1, i + 1)]; return Math.atan2(b[1] - a[1], b[0] - a[0]); };
  const cap = (i, from) => Array.from({ length: 7 }, (_, k) => { const a = dir(i) + from + (Math.PI * k) / 6; return [c[i][0] + c[i][2] * Math.cos(a), c[i][1] + c[i][2] * Math.sin(a)]; });
  return at([...c.map((p, i) => [p[0] - p[2] * Math.sin(dir(i)) * -1, p[1] + p[2] * Math.cos(dir(i)) * -1]), ...cap(c.length - 1, -Math.PI / 2), ...c.map((p, i) => [p[0] - p[2] * Math.sin(dir(i)), p[1] + p[2] * Math.cos(dir(i))]).reverse(), ...cap(0, Math.PI / 2)]);
};
const torso = at(curve([[0.0, 0.1], [0.13, 0.12], [0.215, 0.17], [0.235, 0.27], [0.2, 0.42], [0.16, 0.58], [0.15, 0.7], [0.165, 0.84], [0.16, 0.96], [0, 1.0], [-0.15, 0.96], [-0.155, 0.84], [-0.14, 0.7], [-0.155, 0.58], [-0.2, 0.42], [-0.24, 0.29], [-0.22, 0.2], [-0.13, 0.14]]));
const armR = limb([[0.18, 0.24, 0.062], [0.215, -0.02, 0.054], [0.2, -0.28, 0.044], [0.165, -0.52, 0.034], [0.15, -0.66, 0.036], [0.145, -0.73, 0.022]]);
const armL = limb([[-0.18, 0.25, 0.062], [-0.36, 0.33, 0.054], [-0.5, 0.33, 0.046], [-0.56, 0.13, 0.04], [-0.57, -0.05, 0.03], [-0.565, -0.14, 0.036], [-0.55, -0.21, 0.02]]);
const legR = limb([[0.085, 0.92, 0.08], [0.095, 1.2, 0.068], [0.08, 1.42, 0.05], [0.075, 1.62, 0.046], [0.06, 1.82, 0.026], [0.05, 1.97, 0.03], [0.05, 2.03, 0.014]]);
const legL = limb([[-0.08, 0.92, 0.08], [-0.095, 1.18, 0.066], [-0.1, 1.38, 0.05], [-0.09, 1.56, 0.046], [-0.075, 1.74, 0.026], [-0.07, 1.87, 0.03], [-0.075, 1.93, 0.014]]);
const cap = at(curve([[0.01, -0.17], [0.095, -0.12], [0.125, 0.0], [0.095, 0.1], [0, 0.14], [-0.085, 0.1], [-0.115, 0.0], [-0.08, -0.12]]));
const parts = [torso, armR, armL, legR, legL, cap];
const within = (poly, x, y) => { let h = false; poly.forEach((a, i) => { const c = poly[(i + 1) % poly.length]; if ((a[1] > y) !== (c[1] > y) && x < a[0] + ((y - a[1]) / (c[1] - a[1])) * (c[0] - a[0])) h = !h; }); return h; };
const nearBody = (x, y, g) => { if (Math.abs(x - LCX) > 1.1 || y < HEAD - 1.3 || y > HEAD + 3) return false; return parts.some((p) => within(p, x, y) || p.some(([a, b]) => Math.hypot(a - x, b - y) < g)); };

// clip a line (metres) by a predicate, then plot
const runs = (c, pts, keep) => { let cur = []; const end = () => { if (cur.length > 2) push(c, cur.map(mm)); cur = []; }; for (const p of pts) (keep(p) ? cur.push(p) : end()); end(); };
const ropeX = [1, 2, 3, 4, 5].map((k) => k * LW);
const wet = ([x, y]) => x > 0.03 && x < PW - 0.03 && y > 0.03 && y < PL - 0.03 && !ropeX.some((r) => Math.abs(x - r) < 0.13) && !nearBody(x, y, 0.05);
const line = (c, a, b, keep = wet) => { const L = Math.hypot(b[0] - a[0], b[1] - a[1]), n = Math.ceil(L / 0.02); runs(c, Array.from({ length: n + 1 }, (_, i) => see(a[0] + ((b[0] - a[0]) * i) / n, a[1] + ((b[1] - a[1]) * i) / n)), keep); };

// ---- floor: black lines, then the tiles ------------------------------------
const BAR = 0.125, TE = 2;                      // half width of a lane line; where it stops short
const onBar = (x, y) => { const u = Math.abs((x % LW) - LW / 2); return (u < BAR + 0.02 && y > TE - 0.02 && y < PL - TE + 0.02) || (u < 0.52 && (Math.abs(y - TE) < BAR + 0.02 || Math.abs(y - PL + TE) < BAR + 0.02)); };
for (let k = 0; k < 6; k++) {
  const c = (k + 0.5) * LW, n = 9;
  for (let i = 0; i <= n; i++) { const o = -BAR + (2 * BAR * i) / n;
    line('navy', [c + o, TE + BAR], [c + o, PL - TE - BAR]);
    for (const y of [TE, PL - TE]) line('navy', [c - 0.5, y + o], [c + 0.5, y + o]); }
}
// shadows on the floor: the sun is low, over the left-hand side
const SH = [0.5, 0.3];
const inShadow = (x, y) => parts.some((p) => within(p, x - SH[0], y - SH[1]));
for (let c = -3; c < 3; c += 0.036) runs('navy', Array.from({ length: 500 }, (_, i) => { const x = LCX - 1 + i * 0.006, y = HEAD - 1 + (i * 0.006) * 1.1 + c + 0.6; return [x, y]; })
  .map(([x, y]) => { const [a, b] = disp(x, y); return inShadow(x, y) ? [x + a * 0.45, y + b * 0.45] : [-9, -9]; }), wet);
const TILE = 0.25;
const tile = (a, b) => {                        // a grout line, skipping the lane lines it would cross
  const L = Math.hypot(b[0] - a[0], b[1] - a[1]), n = Math.ceil(L / 0.02); let cur = [];
  const end = () => { if (cur.length > 2) runs('white', cur, wet); cur = []; };
  for (let i = 0; i <= n; i++) { const x = a[0] + ((b[0] - a[0]) * i) / n, y = a[1] + ((b[1] - a[1]) * i) / n; if (onBar(x, y)) end(); else cur.push(see(x, y)); } end();
};
for (let x = TILE / 2; x < PW; x += TILE) if (!ropeX.some((r) => Math.abs(x - r) < 0.13)) tile([x, 0], [x, PL]);
for (let y = TILE / 2; y < PL; y += TILE) for (let k = 0; k < 6; k++) tile([k * LW + 1e-4, y], [(k + 1) * LW - 1e-4, y]);

// ---- ropes -----------------------------------------------------------------
for (const r of ropeX) {
  const near = r === L0 || r === L1, sway = (y) => (near ? 0.22 * inLane(r === L0 ? r + 0.1 : r - 0.1, y)[0] * 0 + 0.02 * Math.sin(y * 5 + r) * clamp((y - HEAD) / 3) : 0);
  for (let y = 0.12, i = 0; y < PL - 0.12; y += 0.125, i++) {
    
    for (const o of [-0.045, -0.015, 0.015, 0.045]) push('white', [mm([r + sway(y) + o, y]), mm([r + sway(y) + o, y + 0.085])]);
  }
}

// ---- fill helper and the swimmer -------------------------------------------
const fill = (c, poly, pitch, ang = 0, keep = () => true) => {  // poly in mm
  const C = Math.cos(ang), Q = Math.sin(ang), P = poly.map(([x, y]) => [x * C + y * Q, -x * Q + y * C]), ys = P.map((p) => p[1]);
  for (let y = Math.min(...ys) + pitch / 2; y < Math.max(...ys); y += pitch) {
    const xs = []; P.forEach((a, i) => { const b = P[(i + 1) % P.length]; if ((a[1] > y) !== (b[1] > y)) xs.push(a[0] + ((y - a[1]) / (b[1] - a[1])) * (b[0] - a[0])); });
    xs.sort((a, b) => a - b);
    for (let i = 0; i + 1 < xs.length; i += 2) if (xs[i + 1] - xs[i] > 0.15) push(c, [xs[i], xs[i + 1]].map((x) => [x * C - y * Q, x * Q + y * C]));
  }
};
const loop = (c, p) => push(c, [...p, p[0]]);
const skin = [torso, armR, armL, legR, legL];
const sm = (p) => at(p).map(mm);
const trunks = sm([[-0.148, 0.75], [0, 0.765], [0.156, 0.75], [0.172, 0.86], [0.175, 1.08], [0.02, 1.1], [0.003, 1.03], [-0.014, 1.1], [-0.175, 1.08], [-0.166, 0.86]]);
const marks = [sm([[0.004, 0.32], [0.012, 0.44], [0.002, 0.56], [0.004, 0.68]]), sm([[0.075, 0.24], [0.115, 0.31], [0.1, 0.39]]), sm([[-0.085, 0.26], [-0.125, 0.33], [-0.105, 0.41]])];
const hid = (i, x, y) => skin.some((q, j) => j < i && within(q, x, y)) || within(cap, x, y);
const dseg = (x, y, a, b) => { const u = b[0] - a[0], v = b[1] - a[1], q = clamp(((x - a[0]) * u + (y - a[1]) * v) / (u * u + v * v)); return Math.hypot(a[0] + q * u - x, a[1] + q * v - y); };
const offInk = ([x, y]) => { const [u, v] = mm([x, y]); return !within(trunks, u, v) && !marks.some((m) => m.some((a, i) => i && dseg(u, v, m[i - 1], a) < 0.33)); };
skin.forEach((p, i) => {                        // white, stopping just inside the outline
  const b = p.map((v) => v[0]), x0 = Math.min(...b), x1 = Math.max(...b), y0 = Math.min(...p.map((v) => v[1])), y1 = Math.max(...p.map((v) => v[1]));
  const q = [...p, p[0]], inn = ([x, y]) => within(p, x, y) && !hid(i, x, y) && offInk([x, y]) && !q.some((a, k) => k && dseg(x, y, q[k - 1], a) < 0.024);
  const flat = i === 2;                         // the bent arm is hatched across, the rest along the body
  for (let u = flat ? y0 : x0; u < (flat ? y1 : x1); u += 0.33 / K) runs('white', Array.from({ length: 400 }, (_, k) => (flat ? [x0 + ((x1 - x0) * k) / 399, u] : [u, y0 + ((y1 - y0) * k) / 399])), inn);
});
skin.forEach((p, i) => {                        // one white pass round the inside squares off the hatch ends
  const n = p.length, ins = p.map((a, k) => { const u = p[(k + n - 2) % n], v = p[(k + 2) % n], l = Math.hypot(v[0] - u[0], v[1] - u[1]) || 1, nx = (v[1] - u[1]) / l, ny = (u[0] - v[0]) / l, o = 0.029;
    return within(p, a[0] + nx * o, a[1] + ny * o) ? [a[0] + nx * o, a[1] + ny * o] : [a[0] - nx * o, a[1] - ny * o]; });
  const c = ins.flatMap((a, k) => { const b = ins[(k + 1) % n]; return [0, 0.5].map((q) => [a[0] + (b[0] - a[0]) * q, a[1] + (b[1] - a[1]) * q]); });
  runs('white', [...c, c[0]], ([x, y]) => within(p, x, y) && !hid(i, x, y) && offInk([x, y]) && !p.some((a, k) => dseg(x, y, a, p[(k + 1) % n]) < 0.024));
});
skin.forEach((p, i) => runs('navy', [...p, p[0]].flatMap((a, k, A) => (k + 1 < A.length ? [0, 0.25, 0.5, 0.75].map((t) => [a[0] + (A[k + 1][0] - a[0]) * t, a[1] + (A[k + 1][1] - a[1]) * t]) : [a])), ([x, y]) => !skin.some((q, j) => j !== i && within(q, x, y)) && !within(cap, x, y)));
marks.forEach((m) => push('navy', m));
fill('navy', trunks, 0.26); loop('navy', trunks);
fill('red', cap.map(mm), 0.28); loop('red', cap.map(mm));

// foam: a tight boil at the feet, a little where the leading hand went in
const foam = (n, cx, cy, sx, sy, l0, l1) => { for (let k = 0; k < n; k++) { const t = R() ** 1.8, x = cx + rr(-1, 1) * sx * (0.35 + t), y = cy + t * sy; if (nearBody(x, y, 0.02)) continue; const a = rr(0, 6.28), l = rr(l0, l1), w = rr(0.8, 1.9); push('white', [0, 1, 2, 3].map((q) => mm([x + l * Math.cos(a + (w * q) / 2), y + l * Math.sin(a + (w * q) / 2)]))); } };
foam(170, LCX - 0.01, HEAD + 2.35, 0.2, 1.5, 0.02, 0.06);

// ---- deck ------------------------------------------------------------------
const rect = (x, y, w, h) => [[x, y], [x + w, y], [x + w, y + h], [x, y + h]];
for (const g of [0, 0.35, 3.2]) loop('navy', rect(X0 - g, Y0 - g, PW * K + 2 * g, PL * K + 2 * g));
const YB = Y0 + PL * K;
for (let k = 0; k < 6; k++) { const c = X0 + (k + 0.5) * LW * K; const b = rect(c - 3.6, YB + 4.4, 7.2, 8.2); loop('navy', b); loop('navy', rect(c - 3.6, YB + 4.4, 7.2, 1.6)); fill('navy', rect(c + 3.6, YB + 5.4, 1.5, 8.2), 0.5, 0.7); }

const DIGIT = ['0,1 1,0 1,4', '0,.8 .5,0 1.5,0 2,.8 2,1.5 0,4 2,4', '0,.4 .6,0 1.5,0 2,.7 1.6,1.7 .9,1.9 1.7,2.1 2,3 1.5,4 .5,4 0,3.5', '1.5,4 1.5,0 0,2.7 2,2.7', '1.9,0 .2,0 .1,1.8 1.2,1.5 2,2.3 1.9,3.4 1.2,4 .3,3.9 0,3.5', '1.7,0 .5,1.4 0,2.8 .5,4 1.4,4 2,3.2 1.7,2.2 .9,1.9 .1,2.6'];
DIGIT.forEach((d, k) => push('navy', d.split(' ').map((q) => q.split(',').map(Number)).map(([x, y]) => [X0 + (k + 0.5) * LW * K + (x - (k ? 1 : 0.5)) * 0.85, YB + 7.6 + y * 0.85])));
// one towel, one pair of flip-flops
const turn = (p, a, cx, cy) => p.map(([x, y]) => [cx + x * Math.cos(a) - y * Math.sin(a), cy + x * Math.sin(a) + y * Math.cos(a)]);
const TX = X0 + 3.5 * LW * K, TY = YB + 24;
{ const a = -0.09, w = 9, h = 5.4, t = turn(rect(-w, -h, 2 * w, 2 * h), a, TX - 1, TY);
  loop('navy', t);
  for (const v of [-7.2, -3.6, 0, 3.6, 7.2]) fill('red', turn(rect(v - 0.95, -h + 0.25, 1.9, 2 * h - 0.5), a, TX - 1, TY), 0.42, a + Math.PI / 2);
  push('navy', turn([[-w, 0.5], [-w * 0.3, 0.8], [w * 0.4, 0.45], [w, 0.7]], a, TX - 1, TY));
  fill('navy', turn([[w, -h + 1.2], [w + 1.5, -h + 2.4], [w + 1.5, h + 1.2], [-w + 1.4, h + 1.2], [-w + 0.2, h], [w, h]], a, TX - 1, TY), 0.5, 0.7); }
const sole = curve([[0, -2.7], [0.95, -2.2], [1.15, -1], [0.8, 0.5], [0.85, 1.8], [0, 2.7], [-0.8, 1.9], [-0.75, 0.5], [-1.05, -1], [-0.85, -2.2]], 6).map(([x, y]) => [x * 1.35, y * 1.3]);
for (const [dx, dy, a] of [[15.5, 0.6, 0.1], [20.6, -0.9, 0.62]]) { const p = turn(sole, a, TX + dx, TY + dy);
  for (let c = -8; c < 8; c += 0.42) { let cur = []; for (let i = 0; i < 160; i++) { const x = TX + dx - 6 + i * 0.075, y = TY + dy + c - 6 + i * 0.075 * 0.85 + 0.9; if (within(p, x - 1.0, y - 0.8) && !within(p, x, y)) cur.push([x, y]); else { if (cur.length > 4) push('navy', cur); cur = []; } } if (cur.length > 4) push('navy', cur); }
  loop('navy', p); for (const o of [0, 0.3]) push('red', turn([[-1.3, 0.1 + o], [-0.7, -1.1 + o], [0, -2.1 + o], [0.7, -1.1 + o], [1.35, 0.1 + o]], a, TX + dx, TY + dy)); }

const page = { width: W * S, height: H * S };
const INK = { white: '#ffffff', navy: '#14264a', red: '#d8372a' }, PEN = { white: 0.4, navy: 0.3, red: 0.4 };
const svg = (res) => toSVG(res, { physicalWidth: `${W}mm`, physicalHeight: `${H}mm`, precision: 2, includeBackground: false, strokeWidth: 0.3 * S, layerColors: INK, layerWidths: Object.fromEntries(Object.entries(PEN).map(([k, v]) => [k, v * S])), preserveLayerOrder: true });
const done = {}; let i = 0;
for (const c of ['navy', 'white', 'red']) {
  const r = (done[c] = orderPlot({ lines: ink[c], ...page })); writeFileSync(join(out, `artwork-layer-${++i}-${c}.svg`), svg(r));
  const p = r.lines.flatMap((l) => l.points), e = (k, f) => (p.reduce((a, q) => f(a, q[k]), f === Math.min ? 1e9 : -1e9) / S).toFixed(1);
  const len = r.lines.reduce((a, l) => a + l.points.slice(1).reduce((b, q, j) => b + Math.hypot(q.x - l.points[j].x, q.y - l.points[j].y), 0), 0) / S / 1000;
  console.log(c, r.lines.length, 'strokes', len.toFixed(1), 'm; x', e('x', Math.min), e('x', Math.max), 'y', e('y', Math.min), e('y', Math.max));
}
// pencil corners for masking the paint; the navy outline covers them
const corners = [[X0, Y0, 1, 1], [X0 + PW * K, Y0, -1, 1], [X0 + PW * K, YB, -1, -1], [X0, YB, 1, -1]].map(([x, y, a, b]) => ({ layer: 'pencil', points: [[x + a * 8, y], [x, y], [x, y + b * 8]].map(([u, v]) => ({ x: u * S, y: v * S })) }));
writeFileSync(join(out, 'artwork-layer-0-pencil-corners.svg'), svg({ ...page, lines: corners }));
const comp = svg({ ...page, lines: [...done.navy.lines, ...done.white.lines, ...done.red.lines] });
writeFileSync(join(out, 'artwork-composite.svg'), comp.replace(/(<svg[^>]*>)/, `$1<rect width="${W * S}" height="${H * S}" fill="#f7f5ef"/><rect x="${X0 * S}" y="${Y0 * S}" width="${PW * K * S}" height="${PL * K * S}" fill="#3fa9b8"/>`));
```

## Wishes

- **A water-surface deformer for `warp-grid`.** Its domes and ripples are static
  shapes. A travelling-wake field would make this a setting instead of a script.
- **Hold-off by pen.** Keeping white clear of navy inside a figure had to be done
  by hand here.
