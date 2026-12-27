# The Rooks Still Use It

*Two pens on tobacco-brown paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> The oak came down years ago. Whoever ploughs the field still goes round it.
>
> The rooks still use it too. Nine of them are sitting in the top of it now, on
> nothing, and a tenth is on its way in.
>
> It is the kind of winter morning when the sun takes the frost off everything
> it can reach. The only white left lies where the oak would have kept the sun
> off: trunk, boughs, twigs, and nine small birds.

A felled tree leaves habits behind it. The picture is made of three: the
plough's, the birds' and the frost's. The tree itself is never drawn. Take away
the stump and you could still work out where it stood, how tall it was and which
way its boughs went.

**Why this one survived.** It reads as a tree's shadow from across a room, and
it takes a second look to notice that there is no tree. The birds are what I
like best. Each one stands exactly where a twig of the missing oak would be, and
each has its own shadow, upside down, at the end of that same twig in the frost.
It also suits the machine: a plough and a plotter both work by drawing one line
beside the last.

**What was thrown away.** Two earlier oaks, grown by filling the crown with
branches, looked like roots; one was a white squid. A forking oak fixed that. I
screened 600 seeds for balance and openness, looked at eight, and kept number 134.

## Materials

| | Colour | Suggested product | Line |
|---|---|---|---|
| Paper | warm mid brown, about `#7d5c45` | Canson Mi-Teintes "Tobacco", smoother side, cut to 297 × 420 mm | |
| Pen 1, earth | black-brown `#1c120d` | pigment fineliner: black, or the darkest sepia you can find | 0.3 mm |
| Pen 2, frost | cold white `#f4f3ee` | Sakura Gelly Roll white 08, or any opaque white gel pen | 0.4 mm |

The hex values are targets, so hold the real sheet against the preview. The
paper must be dark enough for the white to glow and light enough for the furrows
to show. If the brown pen disappears, use black. Don't change the paper to black:
the brown is the soil.

## Process

1. Cut the paper to 297 × 420 mm and tape down all four corners. It must not
   move until both pens are done.
2. Draw a small cross and a line of white on an offcut of the same paper, to
   check that the gel covers and the pen flows on the first touch. The frost has
   thousands of short dashes, so a pen that starts late will thin the twigs.
3. **Pen 1, earth, 0.3 mm:** plot `artwork-layer-1-earth.svg`. This is the
   hedge, furrows, grass, stump and birds.
4. Leave the sheet taped down for 30 minutes.
5. **Pen 2, frost, 0.4 mm:** without moving the paper or the origin, plot
   `artwork-layer-2-frost.svg`. It goes last because it crosses some of the dark
   lines and should sit on top. Plot slowly.
6. Leave it flat overnight. Gel ink stays soft for hours and smears.
7. Optional, by hand: with the white pen, add a few dots along the thickest part
   of the trunk. Leave the twigs and birds alone.
8. Don't fill the sky, and don't draw the tree.

**Presentation.** Float-mount on off-white board in a plain oak frame, with a
spacer so the glass stays off the gel ink. The oak frame is the only oak in it.

## Plot settings

- A3 portrait, 297 × 420 mm, at 100 % scale. Margins are already in the files.
- `artwork-layer-1-earth.svg`: 11,844 strokes, 66.1 m drawn.
- `artwork-layer-2-frost.svg`: 5,096 strokes, 12.2 m drawn.
- Nearest mark to any edge: about 12 mm.
- `artwork-composite.svg` is for looking at, not for plotting.
- It has not been test-plotted.

## A note on the light

The perspective is cheated. A true projection squeezes the trunk and stretches
the crown until it looks like roots, so the shadow is mixed part way towards an
even scale. Positions along each bough are still consistent between the birds
and the frost.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script
below as `make.mjs` anywhere and run:

```sh
node make.mjs . out          # field seed 27, oak 134 (a third argument grows another oak)
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1800
```

No repo code is changed. The composition is drawn in the script; the core
package supplies the noise, stroke ordering and SVG export.

```js
// node make.mjs <repoRoot> <outDir>
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { createNoise, orderPlot, toSVG } =
  await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

// ---- sheet, all in mm ----------------------------------------------------
const W = 297, H = 420, M = 13, S = 4;          // S: px per mm in the SVG
const SEED = 27;
let s = SEED;
const R = () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296;
const rr = (a, b) => a + (b - a) * R();
const nz = createNoise(SEED), N = (x, y) => nz.noise2D(x, y);
const clamp = (v, a = 0, b = 1) => Math.max(a, Math.min(b, v));
const smooth = (a, b, v) => { const t = clamp((v - a) / (b - a)); return t * t * (3 - 2 * t); };
const HZ = 104;                                 // horizon
const CX = 141, D0 = 76;                        // stump: x, and depth below horizon
const DT = 280;                                 // depth where the shadow's tip lands
const CAM = 9, TREE = 16;                       // eye height, height of the oak (m)
const OAK = +(process.argv[4] ?? 134);           // which oak
const dark = [], frost = [];
const push = (arr, pts, layer) => { if (pts.length > 1) arr.push({ layer, points: pts.map(([x, y]) => ({ x: x * S, y: y * S })) }); };

// ---- the oak that isn't there, grown in metres ---------------------------
const nodes = [];
{
  let q = OAK;
  const T = () => (q = (q * 1664525 + 1013904223) >>> 0) / 4294967296;
  for (let i = 0; i < 9; i++) T();
  const tr = (a, b) => a + (b - a) * T();
  const fits = (x, y) => (x / 7.3) ** 2 + ((y - 9.6) / 6.5) ** 2 < 0.9 + 0.22 * N(x * 0.3 + 9, y * 0.3);
  const add = (x, y, r, p) => nodes.push({ x, y, r, p, kids: 0 }) - 1;
  // one bough: wanders, throws side shoots, then forks
  const grow = (from, ang, len, r, gen) => {
    const step = Math.min(0.24, len / 4), n = Math.max(3, Math.round(len / step));
    let i = from, a = ang, kink = tr(-0.12, 0.12), side = T() < 0.5 ? 1 : -1;
    for (let k = 1; k <= n; k++) {
      if (T() < 0.3) kink = tr(-0.2, 0.2);
      const up = Math.atan2(Math.sin(Math.PI / 2 - a), Math.cos(Math.PI / 2 - a));
      a += kink + up * (gen < 2 ? 0.012 : 0.03);
      const x = nodes[i].x + step * Math.cos(a), y = nodes[i].y + step * Math.sin(a);
      if (gen > 1 && !fits(x, y)) break;
      i = add(x, y, r * (1 - 0.32 * (k / n)), i);
      if (gen > 0 && gen < 6 && k > 1 && k < n - 1 && T() < [0, 0.2, 0.26, 0.26, 0.24, 0.18][gen]) {
        grow(i, a + side * tr(0.55, 1.05), len * tr(0.4, 0.65), r * tr(0.4, 0.55), gen + 1); side = -side;
      }
    }
    if (gen >= 6 || r < 0.016) return;
    const f = tr(0.24, 0.46), w = tr(0.38, 0.62);
    grow(i, a + f * (1 - w) * 2, len * tr(0.66, 0.86), r * 0.68 * Math.sqrt(w * 1.75), gen + 1);
    grow(i, a - f * w * 2, len * tr(0.66, 0.86), r * 0.68 * Math.sqrt((1 - w) * 1.75), gen + 1);
  };
  let i = add(0, 0, 0.78, -1);
  for (let k = 1; k <= 20; k++) i = add(0.12 * Math.sin(k * 0.23), k * 0.2, 0.56 + 0.22 * Math.exp(-k / 2.2), i);
  for (const [at, deg, len, r] of [[16, 158, 3.1, 0.2], [18, 28, 3.3, 0.22], [20, 122, 3.0, 0.31], [20, 86, 2.9, 0.27], [20, 55, 3.1, 0.3]])
    grow(at, ((deg + tr(-7, 7)) * Math.PI) / 180, len * tr(0.9, 1.1), r, 1);
  for (const n of nodes) if (n.p >= 0) nodes[n.p].kids++;
}

// Where a point `h` metres up the oak, `u` metres off its axis, casts its shadow
const shade = (u, h) => {
  const q = h / TREE, d = 0.35 / (1 / D0 - q * (1 / D0 - 1 / DT)) + 0.65 * (D0 + q * (DT - D0));
  const sc = (D0 + 0.5 * (d - D0)) / CAM;
  return [CX + u * sc + (d - D0) * 0.03, HZ + d, sc];
};
// Where the same point would stand if the oak were still there
const stand = (u, h) => [CX + (u * D0) / CAM, HZ + D0 - (h * D0) / CAM];

// ---- rooks, perched on the missing branches -------------------------------
const tips = nodes.filter((n) => !n.kids);
const perch = [];
const wants = [[-0.9, 15.6], [0.5, 15.9], [-5.2, 12.9], [4.1, 14.2], [-3.1, 12.6], [2.6, 12.2], [6.4, 11.6], [5.4, 11.1], [-6.6, 9.4]];
for (const [u, h] of wants) {
  let b, bd = 1e9;
  for (const t of tips) { const d = (t.x - u) ** 2 + (t.y - h) ** 2; if (d < bd && t.y > 9.9 && perch.every((q) => Math.hypot(q.x - t.x, q.y - t.y) > 1.3)) { bd = d; b = t; } }
  perch.push(b);
}

const ROOK = [[-0.62, -0.02], [-0.8, 0.12], [-0.5, 0.36], [-0.3, 0.64], [-0.06, 0.84], [0.1, 0.92], [0.18, 1.03], [0.34, 1.07], [0.46, 1.0], [0.8, 0.86], [0.46, 0.85], [0.38, 0.66], [0.33, 0.42], [0.2, 0.22], [0.02, 0.14], [-0.25, 0.12]];
const rookAt = (x, y, k, f, tilt, up = 1) => {  // up = -1 for the shadow, which falls towards us
  const c = Math.cos(tilt), q = Math.sin(tilt);
  return ROOK.map(([a, b]) => [x + f * k * (a * c - (b - 0.1) * q), y - up * k * ((b - 0.1) * c + a * q + 0.12)]);
};
const face = [1, -1, 1, 1, -1, -1, 1, -1, 1];
const birds = perch.map((_, i) => ({ k: rr(5.4, 6.2), f: face[i], tilt: rr(-0.12, 0.2) }));

// ---- shadow mask ----------------------------------------------------------
const Q = 6, MW = W * Q, MH = H * Q, mask = new Uint8Array(MW * MH);
const stamp = (x, y, rx, ry = rx) => {
  for (let j = Math.floor((y - ry) * Q); j <= (y + ry) * Q; j++) for (let i = Math.floor((x - rx) * Q); i <= (x + rx) * Q; i++)
    if (i >= 0 && j >= 0 && i < MW && j < MH && ((i / Q - x) / rx) ** 2 + ((j / Q - y) / ry) ** 2 <= 1) mask[j * MW + i] = 1;
};
for (const n of nodes) {
  if (n.p < 0) continue;
  const p = nodes[n.p];
  for (let k = 0; k <= 16; k++) {
    const t = k / 16, [x, y, sc] = shade(p.x + (n.x - p.x) * t, p.y + (n.y - p.y) * t);
    stamp(x, y, Math.max(0.34, (p.r + (n.r - p.r) * t) * sc));
  }
}
perch.forEach((t, i) => {                       // the birds' shadows sit in the tree's
  const [x, y, sc] = shade(t.x, t.y), b = birds[i], poly = rookAt(x, y - 0.1 * b.k * sc * CAM / D0, b.k * sc * CAM / D0 * 0.95, b.f, b.tilt, -1);
  const ys = poly.map((q) => q[1]), xs = poly.map((q) => q[0]);
  for (let v = Math.min(...ys); v < Math.max(...ys); v += 0.5 / Q) for (let u = Math.min(...xs); u < Math.max(...xs); u += 0.5 / Q) {
    let hit = false;
    poly.forEach((a, j) => { const c = poly[(j + 1) % poly.length]; if ((a[1] > v) !== (c[1] > v) && u < a[0] + ((v - a[1]) / (c[1] - a[1])) * (c[0] - a[0])) hit = !hit; });
    if (hit) stamp(u, v, 0.12);
  }
});
const inShade = (x, y) => { const i = Math.round(x * Q), j = Math.round(y * Q); return i >= 0 && j >= 0 && i < MW && j < MH && mask[j * MW + i] === 1; };

// ---- furrows --------------------------------------------------------------
const pitch = (d) => 0.95 + 2.75 * (clamp(d / 316, 0, 1.2)) ** 0.85;
const LENS = 58, LH = 8.5;                      // half length and height of the island
const bow = (x, d) => {
  const u = Math.abs(x - CX) / LENS, prof = u < 1 ? Math.cos((u * Math.PI) / 2) ** 1.7 : 0;
  const e = d - D0;
  return e >= 0 ? prof * LH * 1.15 * Math.exp(-e / 62) : -prof * LH * 0.85 * Math.exp(e / 17);
};
const ground = (x, d) => HZ + d + bow(x, d) + 0.02 * d ** 0.8 * N(x * 0.006, d * 0.01) + 0.0026 * (x - CX) * clamp(d / 60);
const rows = [];
for (let d = 1.6; d < 299; d += pitch(d)) rows.push(d);
// force one row boundary exactly at the island so it opens cleanly
let bi = rows.reduce((b, d, i) => (Math.abs(d - D0) < Math.abs(rows[b] - D0) ? i : b), 0);
{ const sh = D0 - rows[bi]; for (let i = 0; i < rows.length; i++) rows[i] += sh * Math.exp(-(((i - bi) / 14) ** 2)); }
const edge = (y) => [M + 0.8 * N(3, y * 0.4), W - M + 0.8 * N(8, y * 0.4)];
const inside = (x, y) => y < H - M && x > M - 1 && x < W - M + 1;

rows.forEach((d, i) => {
  const p = pitch(d), big = smooth(1.4, 3.2, p), seed = i * 17.31;
  const yAt = (x, v) => {                       // v: 0 this furrow .. 1 the next
    const a = ground(x, d + (i === bi ? 1e-6 : 0)), b = ground(x, (rows[i + 1] ?? d + p) - (i + 1 === bi ? 1e-6 : 0));
    return a + (b - a) * v + p * 0.085 * N(x * 0.22, seed + v * 1.3) + p * 0.05 * N(x * 0.8, seed + 40 + v);
  };
  const runs = (arr, layer, v, keep, step = 0.45) => {
    let cur = []; const [x0, x1] = edge(HZ + d);
    for (let x = x0; x <= x1; x += step) {
      const y = yAt(x, v);
      if (inside(x, y) && keep(x, y)) cur.push([x, y]);
      else { if (cur.length > 2) push(arr, cur, layer); cur = []; }
    }
    if (cur.length > 2) push(arr, cur, layer);
  };
  // the furrow bottom: a dark line, doubled and tripled as it comes near
  const passes = 1 + Math.round(big * 2);
  for (let k = 0; k < passes; k++)
    runs(dark, 'earth', (k * 0.24) / p, (x) => N(x * 0.045 + k * 9, seed + k * 5) > (k ? -0.35 + k * 0.3 : -0.86 + 0.25 * (1 - big)));
  // turned clods: short leaning strokes hung off the furrow
  const nT = (W * (0.18 + 0.7 * big));
  for (let k = 0; k < nT; k++) {
    const x = rr(M + 1, W - M - 2); if (N(x * 0.05, seed + 70) + rr(-0.5, 0.5) < 0.05) continue;
    const L = p * rr(0.25, 0.62), y = yAt(x, 0.1); if (!inside(x, y + L) || (inShade(x, y + L * 0.7) && R() < 0.75)) continue;
    push(dark, [[x, y], [x + L * 0.33, y + L * 0.55], [x + L * 0.45 + rr(0, 0.5), y + L]], 'earth');
  }
  // frost: laid along the slice, only where the oak's shadow falls
  const nF = Math.max(1, Math.round((p - 0.5) / 0.46));
  for (let k = 0; k < nF; k++) {
    const v = (0.42 + k * 0.46) / p; if (v > 0.93 && nF > 1) continue;
    const jog = (v - 0.5) * p * 0.35;
    runs(frost, 'frost', v, (x, y) => inShade(x + jog + 0.25 * N(x, seed + k), y) && N(x * 0.5, seed + 200 + k * 3) > -0.8, 0.3);
  }
});

// ---- the island: uncut grass and a stump ----------------------------------
const topY = (x) => ground(x, D0 - 1e-6), botY = (x) => ground(x, D0 + 1e-6);
const SW = 6.0, sy = HZ + D0 - 3.4;             // stump half width, top height
for (let k = 0; k < 1500; k++) {
  const x = CX + rr(-LENS, LENS) * 0.93, a = topY(x) + 1.0, b = botY(x) - 0.1; if (b - a < 0.9 || R() > (b - a) / 15) continue;
  const y = rr(a + 0.8, b), L = rr(1.3, 3.1) * (0.6 + 0.4 * (y - a) / (b - a)), lean = 0.9 * N(x * 0.08, 5) + rr(-0.45, 0.45);
  if (Math.abs(x - CX) < SW + 1.2 && y < HZ + D0 + 3.6) continue;
  const g = [[x, y], [x + lean * 0.35, y - L * 0.6], [x + lean, y - L]];
  if (!inShade(x, y)) push(dark, g, 'earth');
}
for (let k = 0; k < 70; k++) {                 // frost on the grass at the foot of the stump
  const x = CX + 0.4 + rr(-5.6, 5.6), y = rr(HZ + D0 + 6.6, botY(x) + 0.5), l = rr(-0.35, 0.35);
  push(frost, [[x, y], [x + l * 0.4, y - 1.1], [x + l, y - rr(1.6, 2.4)]], 'frost');
}
const ell = (cx, cy, a, b, t0 = 0, t1 = 6.2832, w = 0) => Array.from({ length: 49 }, (_, i) => {
  const t = t0 + ((t1 - t0) * i) / 48, q = 1 + w * N(Math.cos(t) * 1.3 + 4, Math.sin(t) * 1.3); return [cx + a * q * Math.cos(t), cy + b * q * Math.sin(t)]; });
for (let k = 0; k < 2; k++) push(dark, ell(CX, sy, SW - k * 0.2, 1.9 - k * 0.12, 0, 6.2832, 0.08), 'earth');
for (const q of [0.78, 0.56, 0.36, 0.16]) push(dark, ell(CX - 0.5, sy, SW * q, 1.9 * q, rr(0, 2), rr(5.2, 7.6), 0.14), 'earth');
for (let k = 0; k <= 34; k++) {
  const t = Math.PI * (k / 34), x = CX + SW * Math.cos(t), y = sy + 1.9 * Math.sin(t), fl = 1 + 0.22 * Math.abs(Math.cos(t)) ** 2;
  push(dark, [[x, y + 0.15], [CX + (x - CX) * (1 + (fl - 1) * 0.3), y + 2.6], [CX + (x - CX) * fl + rr(-0.2, 0.2), y + rr(4.4, 5.6)]], 'earth');
}

// ---- far hedge ------------------------------------------------------------
for (let x = M; x < W - M; x += 0.42) {
  const h = 1.0 + 1.1 * Math.max(0, N(x * 0.045, 60)) + 0.5 * N(x * 0.5, 61);
  if (N(x * 0.02, 66) < -0.62) continue;       // a gateway
  push(dark, [[x, HZ + 0.9], [x + rr(-0.25, 0.25), HZ + 0.9 - h * 0.5], [x + rr(-0.5, 0.5), HZ + 0.9 - h * 1.15]], 'earth');
}

// ---- the birds ------------------------------------------------------------
const solid = (poly, layer = 'earth') => {      // outline plus tight scan-fill
  push(dark, [...poly, poly[0]], layer);
  const ys = poly.map((q) => q[1]);
  for (let y = Math.min(...ys) + 0.12; y < Math.max(...ys); y += 0.2) {
    const xs = [];
    poly.forEach((a, i) => { const b = poly[(i + 1) % poly.length]; if ((a[1] > y) !== (b[1] > y)) xs.push(a[0] + ((y - a[1]) / (b[1] - a[1])) * (b[0] - a[0])); });
    xs.sort((a, b) => a - b);
    for (let i = 0; i + 1 < xs.length; i += 2) if (xs[i + 1] - xs[i] > 0.25) push(dark, [[xs[i] + 0.08, y], [xs[i + 1] - 0.08, y]], layer);
  }
};
const rook = (x, y, b) => {                     // feet at x,y
  solid(rookAt(x, y, b.k, b.f, b.tilt));
  for (const [u, v] of [[0.02, 0.05], [0.12, 0.17]]) push(dark, [[x + b.f * u * b.k, y - 0.15 * b.k], [x + b.f * v * b.k, y + 0.06 * b.k]], 'earth');
};
perch.forEach((t, i) => rook(...stand(t.x, t.y), birds[i]));
// one still on its way in: banking, wings up, seen three-quarters from behind
solid([[-1.62, 0.62], [-1.5, 0.78], [-1.2, 0.84], [-0.72, 0.62], [-0.34, 0.24], [-0.2, 0.26], [-0.08, 0.2], [0.1, 0.2], [0.5, 0.74], [0.98, 1.06], [1.3, 1.1], [1.42, 0.98], [1.26, 0.92], [1.34, 0.78], [1.12, 0.74], [1.14, 0.58], [0.9, 0.5], [0.62, 0.12], [0.42, -0.12], [0.82, -0.3], [0.78, -0.42], [0.62, -0.44], [0.24, -0.24], [-0.06, -0.2], [-0.3, -0.06], [-0.52, -0.08], [-0.36, 0.06], [-0.62, 0.24], [-0.98, 0.44], [-1.22, 0.42], [-1.2, 0.54], [-1.42, 0.52]]
  .map(([a, b]) => [CX + 103 + a * 3.9, 54 - b * 3.9]));

// ---- protect the paper, order, write --------------------------------------
const page = { width: W * S, height: H * S };
const done = (lines) => orderPlot({ lines, ...page });
const E = done(dark), F = done(frost);
const INK = { earth: '#1c120d', frost: '#f4f3ee' }, PEN = { earth: 0.3, frost: 0.4 };
const svg = (res, bg) => toSVG(res, { physicalWidth: `${W}mm`, physicalHeight: `${H}mm`, precision: 2, includeBackground: !!bg, backgroundColor: bg,
  strokeWidth: 0.3 * S, layerColors: INK, layerWidths: { earth: PEN.earth * S, frost: PEN.frost * S }, preserveLayerOrder: true });
writeFileSync(join(out, 'artwork-layer-1-earth.svg'), svg(E));
writeFileSync(join(out, 'artwork-layer-2-frost.svg'), svg(F));
writeFileSync(join(out, 'artwork-composite.svg'), svg({ ...page, lines: [...E.lines, ...F.lines] }, '#7d5c45'));
const len = (r) => r.lines.reduce((a, l) => a + l.points.slice(1).reduce((b, q, i) => b + Math.hypot(q.x - l.points[i].x, q.y - l.points[i].y), 0), 0) / S / 1000;
for (const [n, r] of [['earth', E], ['frost', F]]) {
  const px = r.lines.flatMap((l) => l.points);
  const ext = (k, f) => (px.reduce((a, q) => f(a, q[k]), f === Math.min ? 1e9 : -1e9) / S).toFixed(1);
  console.log(OAK, nodes.length, n, r.lines.length, 'strokes', len(r).toFixed(1), 'm; x', ext('x', Math.min), ext('x', Math.max), 'y', ext('y', Math.min), ext('y', Math.max));
}
```

## Wishes

- **A winter tree generator.** `botanical` grows stems and vines; there is no
  bare, forking, tapering tree with named limbs.
- **Mask-driven marks.** An option for the line generators to switch pens inside
  a silhouette would turn this shadow into a setting.
