# Good for Another Year

*Three pens on ivory cotton rag, A3 portrait, with clear gloss brushed on by hand.*

## Artist statement

There is one in every family. While everyone else is tearing, they slit the
tape with a thumbnail, lift the paper off whole, and smooth it flat on their
knee. *That's good for another year.*

This is that sheet, on the morning of the 26th. The present is gone and
nobody has said what it was, but the paper remembers its shape: four long
folds and two short ones, with diagonals in the corners where the ends were
tucked in. You could measure the box from the drawing. It was 78 mm wide,
36 mm deep and 262 mm long.

The tape remembers too. Three of the four pieces took some of the print with
them when they were peeled back. The two bald patches on the left are exactly
where the two right-hand tapes were stuck when the sheet went round the box,
and the torn skin is still on the tape. The patch at the lower right belongs
to the tape at the bottom. The tape at the top let go cleanly. Nobody needs to
notice any of this, but anyone who does can wrap the box again in their head.

What draws me to it is that stripes are the most mechanical thing a plotter
can do, and here they carry all the tenderness. Nothing outlines a fold. You
see it because the stripes bend there, the red closes up on the side away from
the window and opens on the side towards it, and the print has cracked white
along the crease.

**Why this one survived.** The first version had folds and crumples of equal
weight, so it was only a crumpled sheet, with no box in it. Quietening the
crumples and hardening the folds made it about something. Narrower stripes
(27 mm repeat) were busier and hid the folds; the 34 mm repeat gives each fold
a big shape to bend. The first torn patches looked like flowers and were
redrawn as tongues, square where the tape ended and ragged where the paper
gave way. Six seeds were compared.

## Materials

| | |
|---|---|
| Paper | Hot-press 100% cotton rag, 300 gsm, natural/ivory white `#f4efe4`, A3 (297 × 420 mm). For example Arches Hot Press Natural White, cut to size. |
| Pen 1, red | Pillar-box red `#c8321f`, waterproof pigment ink, **0.4 mm** line |
| Pen 2, green | Fir green `#1f5a46`, waterproof pigment ink, **0.4 mm** line |
| Pen 3, grey | Warm slate grey `#5c5a5c`, waterproof pigment ink, **0.25 mm** line |
| Tape | Clear **gloss** acrylic medium or varnish, and a 10 mm flat synthetic brush |
| Frame | Pale wood box frame, float mount, no window mat |

The hex values are what matter. Use the nearest pigment fineliner, or a
refillable technical pen with mixed ink if the off-the-shelf green is too
bright. The red and green lines sit 0.42 mm apart, so a pen much wider than
0.45 mm will close up the tone steps.

## Process

1. Tape the sheet to the bed, portrait. Mark two corners on the bed so it can
   be put back exactly. The sheet should not move between pens.
2. Plot `artwork-layer-1-red.svg` with the red 0.4 mm pen.
3. Without moving the paper, change to green and plot
   `artwork-layer-2-green.svg` with the 0.4 mm pen. The two inks never cross,
   so no drying time is needed beyond a few minutes.
4. **Wait at least one hour.** The grey crosses both colours and will drag
   them if they are wet.
5. Plot `artwork-layer-3-grey.svg` with the grey 0.25 mm pen. This is all of
   the shade, plus the sheet edge, tape, torn patches and cast shadow. A small
   misregistration (up to about 0.3 mm) does no harm.
6. Leave overnight. Test the gloss on a scrap with all three inks first.
7. **The tape.** Brush one thin, even coat of clear gloss inside each of the
   four drawn tape rectangles, stopping exactly at the outline. Brush along
   the length of the tape. Let it dry for two hours, then add a second coat.
   Face-on it is almost invisible; from the side, four pieces of tape catch
   the light on an otherwise matt sheet.
8. Sign in pencil at lower right, below the cast shadow. Float mount so the
   whole A3 sheet shows, with a shadow gap of about 8 mm.

Do not fold the sheet. The point is that it is flat.

## Plot settings

- A3 portrait, 1:1, no scaling. The SVGs are in millimetres (`viewBox` 297 × 420).
- The drawing sits inside x 20.0–287.9 mm and y 32.6–386.5 mm. The nearest
  edge is **9.1 mm**, on the right, where the tapes stick out.
- One pen at one width per layer, plain stroked paths.

| Layer | Pen | Strokes | Drawn | Pen-up |
|---|---|---|---|---|
| 1 red | 0.4 mm | 1,390 | 41.7 m | 4.3 m |
| 2 green | 0.4 mm | 412 | 17.6 m | 1.9 m |
| 3 grey | 0.25 mm | 2,109 | 24.6 m | 6.1 m |

`artwork.svg` is all three layers together for viewing. Plot the layer files.

## Reproduction

Seed **26**. Save the script below as `wrap.mjs` anywhere outside the repo,
then from the repo root:

```sh
pnpm install && pnpm build
node /path/to/wrap.mjs OUTDIR 26
node scripts/svg-to-png.mjs OUTDIR/artwork.svg OUTDIR/preview.png --width 1600
```

The four SVGs come out byte for byte. The paper is a height field: the box
folds, computed from the box's dimensions, plus creases from the repo's
`fracture` crack simulation, plus a slow simplex undulation. The stripes are
ruled on the flat sheet and then displaced by that relief. Noise, stroke
ordering and SVG export also come from `packages/core`.

```js
// Good for Another Year. Run from the repo root after pnpm build: node wrap.mjs OUTDIR 26
import { writeFileSync, mkdirSync } from 'node:fs';
import { pathToFileURL } from 'node:url';
const core = await import(pathToFileURL(process.cwd() + '/packages/core/dist/index.js').href);
const { createNoise, simulateFracture, optimizePlot, toSVG } = core;

const OUT = process.argv[2], SEED = Number(process.argv[3] ?? 26);
const O = Object.assign({
  W: 78, H: 36, L: 262, E: 29, lap: 14,       // the box, mm: face width, depth, length; end flap; overlap
  rot: -1.6, cx: 148.5, cy: 208,              // how it lies on the page
  foldA: 6.4, foldW: 11, crumA: 1.15, crumW: 6.5,// fold / crumple relief, mm
  kx: 0.62, ky: 0.62,                         // oblique view: how far relief shifts the print
  period: 34, red: 14.5, stripeDeg: 52,
  pitch: 0.42, greyPitch: 0.55, t1: 0.17, t2: 0.36, hi: -0.2, g1: 0.115, g2: 0.2, g3: 0.36,
  density: 0.4, gapMin: 2.2, runMin: 3, crack: 0.42,
}, JSON.parse(process.argv[4] ?? '{}'));
const PW = 297, PH = 420;

let st = (SEED * 7919 + 17) & 0x7fffffff;
const rnd = () => (st = (Math.imul(st, 1103515245) + 12345) & 0x7fffffff) / 0x7fffffff;
for (let i = 0; i < 9; i++) rnd();
const noise = createNoise(SEED), noise2 = createNoise(SEED + 501);
const clamp = (x, a, b) => Math.max(a, Math.min(b, x));
const smooth = (a, b, x) => { const t = clamp((x - a) / (b - a), 0, 1); return t * t * (3 - 2 * t); };

// ---------------------------------------------------------------- the sheet
// u runs round the box: half-back | side | face | side | half-back + overlap
const { W, H, L, E, lap } = O;
const SW = 2 * W + 2 * H + lap, SH = L + 2 * E;
const f1 = W / 2, f2 = f1 + H, f3 = f2 + W, f4 = f3 + H;
const v1 = E, v2 = E + L;
// segment folds: [ax, ay, bx, by, amplitude (sign = ridge / valley)]
const folds = [];
for (const [u, a] of [[f1, 1], [f2, 1.1], [f3, 1.1], [f4, 1]]) folds.push([u, v1 - 2, u, v2 + 2, a]);
folds.push([0, v1, SW, v1, 1], [0, v2, SW, v2, 1]);
const e = E * 1.02;
for (const [u, dir] of [[f1, -1], [f2, 1], [f3, -1], [f4, 1]]) {
  folds.push([u, v1, u, 0, 0.5], [u, v2, u, SH, 0.5]);
  folds.push([u, v1, u + dir * e, v1 - e, -0.85], [u, v2, u + dir * e, v2 + e, -0.85]);
}
// crumple: the repo's own crack-propagation sim, re-read as creases
const K = 4;
const sim = simulateFracture({
  x0: 0, y0: 0, x1: SW * K, y1: SH * K, generations: 3, crackDensity: O.density, stressScale: 0.35,
  straightness: 0.93, jitter: 0.12, anisotropy: 0, anisotropyAngle: 0, arrestThreshold: 0.28,
  captureRadius: 12, edgeNucleation: 0.3, step: 4,
}, rnd, createNoise(SEED + 1), createNoise(SEED + 8101));
// ---------------------------------------------------------------- relief grid
const G = 0.5, nx = Math.ceil(SW / G) + 3, ny = Math.ceil(SH / G) + 3;
const h = new Float64Array(nx * ny);
function stampPolyline(pts, amp, w, fadeEnds) {
  // nearest distance to the whole polyline, so joints do not double up
  const R = w * 4, m = new Map(); let len = 0; const cum = [0];
  for (let i = 1; i < pts.length; i++) cum.push(len += Math.hypot(pts[i].x - pts[i - 1].x, pts[i].y - pts[i - 1].y));
  if (len < 1) return;
  for (let i = 1; i < pts.length; i++) {
    const a = pts[i - 1], b = pts[i], dx = b.x - a.x, dy = b.y - a.y, l2 = dx * dx + dy * dy || 1e-9;
    const i0 = Math.max(0, Math.floor((Math.min(a.x, b.x) - R) / G)), i1 = Math.min(nx - 1, Math.ceil((Math.max(a.x, b.x) + R) / G));
    const j0 = Math.max(0, Math.floor((Math.min(a.y, b.y) - R) / G)), j1 = Math.min(ny - 1, Math.ceil((Math.max(a.y, b.y) + R) / G));
    for (let j = j0; j <= j1; j++) for (let k = i0; k <= i1; k++) {
      const x = k * G, y = j * G, t = clamp(((x - a.x) * dx + (y - a.y) * dy) / l2, 0, 1);
      const d = Math.hypot(x - a.x - t * dx, y - a.y - t * dy);
      if (d > R) continue;
      const id = j * nx + k, old = m.get(id);
      if (!old || d < old[0]) m.set(id, [d, cum[i - 1] + t * Math.sqrt(l2)]);
    }
  }
  for (const [id, [d, s]] of m) {
    const f = fadeEnds ? Math.min(1, Math.min(s, len - s) / (w * 1.5) + 0.12) : 1;
    // a tent with a soft foot: sharp on the crease, dying into the sheet
    h[id] += amp * f * Math.exp(-d / w);
  }
}
for (const [ax, ay, bx, by, a] of folds) {
  const n = 24, pts = [];
  for (let i = 0; i <= n; i++) { const t = i / n; pts.push({ x: ax + (bx - ax) * t, y: ay + (by - ay) * t }); }
  const steep = Math.abs(a) < 0.95 ? 0.75 : 1;
  stampPolyline(pts, a * O.foldA * steep, O.foldW * steep, false);
}
for (const c of sim.cracks) {
  const pts = c.points.map((p) => ({ x: p.x / K, y: p.y / K }));
  const s = rnd() < 0.5 ? -1 : 1, g = [1, 0.75, 0.5][c.generation] ?? 0.4;
  stampPolyline(pts, s * O.crumA * g * (0.6 + 0.8 * rnd()), O.crumW * (0.6 + 0.5 * g), true);
}
for (let j = 0; j < ny; j++) for (let k = 0; k < nx; k++)
  h[j * nx + k] += 1.6 * noise.noise2D(k * G / 70, j * G / 90);

const Hh = (u, v) => {
  const x = clamp(u / G, 0, nx - 1.001), y = clamp(v / G, 0, ny - 1.001), i = x | 0, j = y | 0, a = x - i, b = y - j, q = j * nx + i;
  return (h[q] * (1 - a) + h[q + 1] * a) * (1 - b) + (h[q + nx] * (1 - a) + h[q + nx + 1] * a) * b;
};
// light from upper left: shade > 0 falls away from it
const shade = (u, v) => {
  const d = 0.8, gx = (Hh(u + d, v) - Hh(u - d, v)) / (2 * d), gy = (Hh(u, v + d) - Hh(u, v - d)) / (2 * d);
  return -(gx * 0.66 + gy * 0.75);
};
const jig = (u, v, k) => 0.035 * noise2.noise2D(u / 5 + k * 7.3, v / 5);
// ---------------------------------------------------------------- the edge
const cut = (x, k) => 0.7 * noise2.noise2D(x / 45, 40 * k) + 0.18 * noise2.noise2D(x / 7, 40 * k + 9);
const inside = (u, v) => u > cut(v, 1) && u < SW + cut(v, 2) && v > cut(u, 3) && v < SH + cut(u, 4);
// tape: [cu, cv, half-length, half-width, angle] in sheet space
const tapes = [[SW, SH * 0.30, 17, 9, 0.05], [SW, SH * 0.665, 16, 9, -0.07], [f2 + W * 0.52, 0, 16, 9, Math.PI / 2 + 0.06], [f2 + W * 0.47, SH, 15, 9, Math.PI / 2 - 0.05]];
const zig = (y) => 0.75 * Math.abs(((y / 1.5) % 2 + 2) % 2 - 1);
const inTape = (u, v, pad = 0) => tapes.findIndex(([cu, cv, a, b, t]) => {
  const x = (u - cu) * Math.cos(t) + (v - cv) * Math.sin(t), y = -(u - cu) * Math.sin(t) + (v - cv) * Math.cos(t);
  return Math.abs(y) < b + pad && Math.abs(x) < a + zig(y) + pad;
});
// Undo the wrapping: each tape's free half was stuck somewhere else on this same sheet.
// Seam tapes came down on the left edge (one circumference = SW - lap to the left); the
// bottom tape crossed the end of the box on to the back. There the print tore off with it.
const scars = [ // [on tape #, where the tear starts and gives out along the tape, half-width, across the end?]
  [0, 15.6, 3.2, 7.4, 0], [1, 14.8, 5.4, 6.6, 0], [3, 13.8, 2.6, 7.2, 1],
].map(([k, x1, x0, hw, end], id) => {
  const [cu, cv, , , t] = tapes[k];
  // a tongue: square where the tape ended, narrowing in torn steps to where the skin gave
  const half = (q, side) => hw * Math.sqrt(Math.max(0, 1 - Math.pow(1 - q, 2.6))) * (0.86 + 0.2 * noise2.noise2D(q * 2.2 + id * 13, side * 7) + 0.07 * noise2.noise2D(q * 11 + id * 13, side * 7 + 3));
  const lean = 2.2 * noise2.noise2D(id * 17 + 3, 5), mid = (q) => lean * (1 - q) * (1 - q);
  // seam: slide back one circumference. end: the point sits E-deep flap + x round an H-tall end
  const land = ([px, py]) => {
    const u = cu + px * Math.cos(t) - py * Math.sin(t), v = cv + px * Math.sin(t) + py * Math.cos(t);
    return end ? [SW - lap - (u - (f2 + W / 2)), SH - E + (H - E) - (v - SH)] : [u - (SW - lap), v];
  };
  const poly = []; for (const side of [1, -1]) for (let i = 0; i <= 44; i++) {
    const q = side > 0 ? i / 44 : 1 - i / 44;
    poly.push([x0 + (x1 - x0) * q, mid(q) + side * half(q, side)]);
  }
  return { k, poly, scar: poly.map(land) };
});
const inPoly = (P, x, y) => { let c = false; for (let i = 0, j = P.length - 1; i < P.length; j = i++) if ((P[i][1] > y) !== (P[j][1] > y) && x < (P[j][0] - P[i][0]) * (y - P[i][1]) / (P[j][1] - P[i][1]) + P[i][0]) c = !c; return c; };
const scarred = (u, v) => scars.some((s) => inPoly(s.scar, u, v));
// ---------------------------------------------------------------- to page
const cr = Math.cos(O.rot * Math.PI / 180), sr = Math.sin(O.rot * Math.PI / 180);
const flat = (u, v) => { const x = u - SW / 2, y = v - SH / 2; return { x: O.cx + x * cr - y * sr, y: O.cy + x * sr + y * cr }; };
const page = (u, v) => { const p = flat(u, v), z = Hh(u, v); return { x: p.x - O.kx * z, y: p.y - O.ky * z }; };

const lines = { red: [], green: [], grey: [] };
function simplify(p, tol = 0.012) {
  if (p.length > 8 && Math.hypot(p[0].x - p[p.length - 1].x, p[0].y - p[p.length - 1].y) < 0.01) { const m = p.length >> 1; return [...simplify(p.slice(0, m + 1), tol), ...simplify(p.slice(m), tol).slice(1)]; }
  if (p.length < 3) return p;
  const keep = new Uint8Array(p.length); keep[0] = keep[p.length - 1] = 1; const stack = [[0, p.length - 1]];
  while (stack.length) {
    const [a, b] = stack.pop(); let m = 0, mi = 0; const dx = p[b].x - p[a].x, dy = p[b].y - p[a].y, l = Math.hypot(dx, dy) || 1e-9;
    for (let i = a + 1; i < b; i++) { const d = Math.abs((p[i].x - p[a].x) * dy - (p[i].y - p[a].y) * dx) / l; if (d > m) { m = d; mi = i; } }
    if (m > tol) { keep[mi] = 1; stack.push([a, mi], [mi, b]); }
  }
  return p.filter((_, i) => keep[i]);
}
// walk a straight line in sheet space, pen down while test() holds
function rule(pen, o, d, len, test, tone, minLen = 1.4) {
  let run = [];
  const flush = () => { if (run.length > 1) { let l = 0; for (let i = 1; i < run.length; i++) l += Math.hypot(run[i].x - run[i - 1].x, run[i].y - run[i - 1].y); if (l >= minLen) lines[pen].push({ points: simplify(run), layer: pen }); } run = []; };
  const n = Math.floor(len / 0.3), on = new Uint8Array(n + 1);
  if (tone) { // a hand commits: close hesitations, drop specks
    for (let i = 0; i <= n; i++) on[i] = tone(o[0] + d[0] * i * 0.3, o[1] + d[1] * i * 0.3) ? 1 : 0;
    for (const [val, min] of [[0, O.gapMin], [1, O.runMin]]) for (let i = 0; i <= n;) {
      let j = i; while (j <= n && on[j] === on[i]) j++;
      if (on[i] === val && (j - i) * 0.3 < min) on.fill(1 - val, i, j);
      i = j;
    }
  } else on.fill(1);
  for (let i = 0; i <= n; i++) {
    const u = o[0] + d[0] * i * 0.3, v = o[1] + d[1] * i * 0.3;
    if (on[i] && inside(u, v) && test(u, v)) run.push(page(u, v)); else flush();
  }
  flush();
}
function field(pen, deg, pitch, fn) {
  const a = deg * Math.PI / 180, d = [Math.cos(a), Math.sin(a)], n = [-d[1], d[0]], D = Math.hypot(SW, SH) / 2 + 2;
  for (let k = Math.ceil(-D / pitch); k * pitch <= D; k++) {
    const t = k * pitch, f = fn(k, t); if (!f) continue;
    const j = 0.05 * noise2.noise2D(k * 3.1, 77);
    rule(pen, [SW / 2 + n[0] * (t + j) - d[0] * D, SH / 2 + n[1] * (t + j) - d[1] * D], d, 2 * D, f[0], f[1], f[2]);
  }
}
// PRINT: one broad red stripe, a green pair between; tone = how many lines are down
const cracked = (u, v) => { // print flakes off a hard fold and leaves a white hairline
  for (const [ax, ay, bx, by, a] of folds) {
    const dx = bx - ax, dy = by - ay, l = Math.hypot(dx, dy), s = ((u - ax) * dx + (v - ay) * dy) / l;
    if (s < 0 || s > l) continue;
    const d = Math.abs((u - ax) * dy - (v - ay) * dx) / l;
    if (d < O.crack * Math.abs(a) * (0.75 + 0.6 * noise2.noise2D(s / 9 + ax, d + ay))) return true;
  }
  return false;
};
const bare = (u, v) => inTape(u, v) < 0 && !cracked(u, v) && !scarred(u, v);
const mod = (a, b) => ((a % b) + b) % b;
field('red', O.stripeDeg, O.pitch, (k, t) => {
  if (mod(t, O.period) >= O.red) return null;
  const c = mod(k, 4);
  if (c === 0) return [bare];
  if (c === 2) return [bare, (u, v) => shade(u, v) + jig(u, v, k) > O.hi];
  return [bare, (u, v) => shade(u, v) + jig(u, v, k) > (c === 1 ? O.t1 : O.t2)];
});
field('green', O.stripeDeg, O.pitch, (k, t) => {
  const m = mod(t, O.period) - O.red - (O.period - O.red) / 2;
  if (Math.abs(Math.abs(m) - 2.1) > 0.85) return null;
  return [bare];
});
// SHADE: a level grey hatch that only exists where the paper turns from the light
field('grey', O.greyDeg ?? -14, O.greyPitch, (k) => {
  const c = mod(k, 4), th = c === 0 ? O.g1 : c === 2 ? O.g2 : O.g3;
  return [() => true, (u, v) => shade(u, v) + jig(u, v, k + 50) > th];
});
// EDGE of the sheet, and the shadow it throws
const edge = (pts) => lines.grey.push({ points: simplify(pts), layer: 'grey' });
const top = [], right = [], bot = [], left = [];
for (let u = 0; u <= SW; u += 0.5) { top.push([u, cut(u, 3)]); bot.push([u, SH + cut(u, 4)]); }
for (let v = 0; v <= SH; v += 0.5) { left.push([cut(v, 1), v]); right.push([SW + cut(v, 2), v]); }
for (const side of [top, right, bot, left]) edge(side.map(([u, v]) => page(u, v)));
const onSheet = (p) => { // invert the oblique view by fixed-point
  let u = 0, v = 0, qx = p.x, qy = p.y;
  for (let i = 0; i < 12; i++) { const x = qx - O.cx, y = qy - O.cy; u = x * cr + y * sr + SW / 2; v = -x * sr + y * cr + SH / 2; const z = Hh(u, v); qx = (qx + p.x + O.kx * z) / 2; qy = (qy + p.y + O.ky * z) / 2; }
  return [u, v];
};
{
  const Lx = 0.66, Ly = 0.75, dd = 0.62; // shadow: horizontal strokes hugging the right and lower edges
  const casts = (x, y) => { // is this bare-page point behind the sheet as seen from the light?
    for (let s = 0.4; s < 11; s += 0.4) {
      const [u, v] = onSheet({ x: x - Lx * s, y: y - Ly * s });
      if (inside(u, v)) return (Hh(u, v) + 3.2) * 0.8 > s;
    }
    return false;
  };
  for (let y = 20; y < PH - 6; y += dd) {
    let run = [];
    const flush = () => { if (run.length > 2) edge(run); run = []; };
    for (let x = 14; x < PW - 6; x += 0.35) {
      const [u, v] = onSheet({ x, y });
      const near = u > SW - 6 || v > SH - 6;
      if (near && !inside(u, v) && inTape(u, v, 0.3) < 0 && casts(x, y)) run.push({ x, y: y + 0.05 * noise2.noise2D(x / 6, y) }); else flush();
    }
    flush();
  }
}
// TAPE: outline with pinked ends, a few glints; the print under it came away
for (const [cu, cv, a, b, t] of tapes) {
  const P = (x, y) => page(cu + x * Math.cos(t) - y * Math.sin(t), cv + x * Math.sin(t) + y * Math.cos(t));
  const ring = [];
  for (let x = -a; x <= a; x += 0.5) ring.push(P(x, -b));
  for (let y = -b; y <= b; y += 0.25) ring.push(P(a + zig(y), y));
  for (let x = a; x >= -a; x -= 0.5) ring.push(P(x, b));
  for (let y = b; y >= -b; y -= 0.25) ring.push(P(-a - zig(y), y));
  ring.push(ring[0]); edge(ring);
  for (const [y, x0, x1] of [[-b + 1.4, -a * 0.8, a * 0.35], [-b + 2.3, -a * 0.8, -a * 0.1], [b - 1.5, -a * 0.1, a * 0.85]]) {
    const g = []; for (let x = x0; x <= x1; x += 0.5) g.push(P(x, y)); edge(g);
  }
}
// SCARS: ragged lip where the print tore, and the lost skin still on the tape
for (const { k, poly, scar } of scars) {
  const [cu, cv, , , t] = tapes[k];
  const ring = (pts) => { const n = []; for (let i = 0; i <= pts.length; i++) n.push(pts[i % pts.length]); return n; };
  edge(ring(scar).map(([u, v]) => page(u, v)));
  const T = (x, y) => page(cu + x * Math.cos(t) - y * Math.sin(t), cv + x * Math.sin(t) + y * Math.cos(t));
  edge(ring(poly).map(([x, y]) => T(x, y)));
  for (let y = -9; y < 9; y += 1.05) { // back of the torn skin, seen through the tape
    let run = []; const fl = () => { if (run.length > 4) edge(run); run = []; };
    for (let x = 0; x < 18; x += 0.3) if (inPoly(poly, x, y)) run.push(T(x, y)); else fl();
    fl();
  }
}
// ---------------------------------------------------------------- write
const INK = { red: '#c8321f', green: '#1f5a46', grey: '#5c5a5c' };
const PENW = { red: 0.4, green: 0.4, grey: 0.25 };
mkdirSync(OUT, { recursive: true });
const phys = { physicalWidth: '297mm', physicalHeight: '420mm', precision: 3, optimizePaths: false };
const all = [];
for (const p of ['red', 'green', 'grey']) {
  const r = optimizePlot({ width: PW, height: PH, lines: lines[p] }, { mergeTolerance: 0 });
  let l = 0; for (const q of r.lines) for (let i = 1; i < q.points.length; i++) l += Math.hypot(q.points[i].x - q.points[i - 1].x, q.points[i].y - q.points[i - 1].y);
  let x0 = 1e9, y0 = 1e9, x1 = 0, y1 = 0; for (const q of r.lines) for (const c of q.points) { x0 = Math.min(x0, c.x); x1 = Math.max(x1, c.x); y0 = Math.min(y0, c.y); y1 = Math.max(y1, c.y); }
  console.log(p, r.lines.length, 'strokes', (l / 1000).toFixed(1) + ' m', 'pen-up', (core.measurePenTravel(r) / 1000).toFixed(1) + ' m', [x0, y0, x1, y1].map((v) => v.toFixed(1)).join(' '));
  writeFileSync(`${OUT}/artwork-layer-${all.push(r)}-${p}.svg`, toSVG(r, { strokeColor: INK[p], strokeWidth: PENW[p], ...phys }));
}
writeFileSync(`${OUT}/artwork.svg`, toSVG({ width: PW, height: PH, lines: all.flatMap((r) => r.lines) }, { layerColors: INK, layerWidths: PENW, layerBlend: { green: 'multiply', grey: 'multiply' }, includeBackground: true, backgroundColor: '#f4efe4', preserveLayerOrder: true, ...phys }));
```

## Wishes

- **A paper/relief generator.** A height field that any line pattern can be
  draped over, with tone taken from its slope, would let `ink-field`,
  `warp-grid`, `ribbon-weave` or a tartan be shown as folded cloth or paper.
- **Fracture creases as data in the web stack**, so a crack network can
  displace the layer beneath it instead of only being drawn on top.
- **Tone runs with hysteresis** as a shared helper: close short gaps, drop
  short specks. It removed most of the "computed" look here.
