# All That's Left Is Sky

*Five pens on warm white paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> The edges went in on Boxing Day. The church was done by the twenty-eighth.
> Everybody helped with the mountains.
>
> Now it is New Year's Day, and all that's left is sky.
>
> Also, nobody can find the boat.

This is a 210-piece jigsaw on a white table: 167 pieces are in and 43 are not. The
sky is ruled in level blue lines, the way an engraver would do it, so as soon as a
piece comes loose its lines tip over. You can see exactly how far each one has to turn
to get home. It is a picture of a mess in which every part knows which way is up.

It reads in two steps. First the scatter of blue above the finished valley, then the
single hole in the lake. The piece that fills it is lying in plain sight among the sky.

The holes and the loose pieces are the same 43 shapes. If you cut them out, they would
fit.

**The cull.** In the first version the two big firs were sawtooth walls. They are now
drawn bough by bough. The treeline had a gap where the mountain fell straight into the
lake, and the boat's piece had a socket bitten out of it. Six seeds were compared. Seed
4 won for its split peak and for the gap in the sky, which wraps around it.

## Materials

| | Colour | Suggested | Width |
|---|---|---|---|
| Paper | warm white `#fbf9f3` | smooth hot-press cotton, 250–300 gsm, 297 × 420 mm | |
| Pen 1, grey | cool grey `#9aa0a6` | pigment fineliner, light cool grey | 0.25 mm |
| Pen 2, blue | sky blue `#2b6cc4` | pigment fineliner, mid blue | 0.35 mm |
| Pen 3, green | fir green `#2f6b4a` | pigment fineliner, dark green | 0.3 mm |
| Pen 4, red | poppy red `#d8412f` | pigment fineliner, warm red | 0.35 mm |
| Pen 5, ink | blue-black `#1f2a44` | pigment fineliner, blue-black | 0.3 mm |

Keep the blue at 0.35 mm or finer. The top of the sky is ruled at a 0.66 mm pitch, and a
fatter pen would close it into a flat block and lose the tilt of the lines.

## Process

1. Tape the sheet down on all four edges and leave it there for all five pens. There are
   no registration marks: the layers line up because the paper and page origin do not move.
2. Plot `artwork-layer-1-grey.svg`: the cut lines between pieces that are joined.
3. Plot `artwork-layer-2-blue.svg`: sky and water.
4. Plot `artwork-layer-3-green.svg`: firs, forest, grass and their reflections.
5. Plot `artwork-layer-4-red.svg`: roofs, spire, poppies and the boat's sails.
6. Plot `artwork-layer-5-ink.svg` last: mountains, village, every open edge and the
   shadows. It sharpens all the outlines, so do not move it earlier.
7. Let each pen dry for five minutes before the next. Leave the finished sheet for an
   hour before lifting the tape.

**Presentation.** Float mount in a thin pale wood frame, with no window mat: the white
paper is the table. Title in pencil on the back.

**Optional, for a second copy.** Plot it again on 300 gsm board, cut out the boat's piece
with a scalpel, and hide it somewhere in the same house as the framed one.

## Plot settings

- A3 portrait, 297 × 420 mm, plotted at 100 %. The drawing stays at least 16 mm inside
  every edge.
- Pen-down travel: grey 8.2 m in 289 strokes, blue 23.3 m in 3,921, green 14.6 m in
  7,721, red 0.7 m in 199, ink 22.5 m in 8,735.
- Strokes are already ordered to cut pen-up travel. Do not merge paths in the plotter
  software.
- `artwork-composite.svg` is all five layers on a paper-coloured background, for viewing
  only. Do not plot it.
- It has not been test-plotted.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script below as
`make.mjs` anywhere and run:

```sh
node make.mjs . out 4
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1800
```

It takes about 15 seconds. Two runs gave byte-identical SVGs. No repo code is changed. The
composition is drawn in the script; the core package supplies the noise, the stroke
ordering and the SVG export.

```js
// node make.mjs <repoRoot> <outDir> [seed]
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { orderPlot, toSVG, createNoise } = await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

const W = 297, H = 420, S = 10, SEED = +(process.argv[4] ?? 4);          // S: svg units per mm
let s = SEED; const R = () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296;
for (let i = 0; i < 9; i++) R();
const rr = (a, b) => a + (b - a) * R();
const { hypot, cos, sin, atan2, PI, min, max, abs, floor, ceil, sqrt, round } = Math;
const clamp = (v, a = 0, b = 1) => max(a, min(b, v)), mix = (a, b, t) => a + (b - a) * t;
const smooth = (a, b, v) => { const t = clamp((v - a) / (b - a)); return t * t * (3 - 2 * t); };
const noise = createNoise({ seed: SEED }), nz = (x, y) => noise.noise2D(x, y);

// ---- a raster that remembers who was painted last; every clip in the piece uses one ------
const Q = 10;                                                            // raster cells per mm
class Sheet {
  constructor(w, h, v = 0) { this.w = round(w * Q); this.h = round(h * Q); this.d = new Int32Array(this.w * this.h).fill(v); }
  at(x, y) { const i = floor(x * Q), j = floor(y * Q); return i < 0 || j < 0 || i >= this.w || j >= this.h ? -9 : this.d[j * this.w + i]; }
  span(P, f) {                                                           // scan-fill a polygon
    let a = 1e9, b = -1e9; for (const p of P) { a = min(a, p[1]); b = max(b, p[1]); }
    for (let j = max(0, floor(a * Q)); j <= min(this.h - 1, ceil(b * Q)); j++) {
      const y = (j + .5) / Q, X = [];
      for (let i = 0, k = P.length - 1; i < P.length; k = i++) if ((P[i][1] > y) !== (P[k][1] > y)) X.push(P[k][0] + (P[i][0] - P[k][0]) * (y - P[k][1]) / (P[i][1] - P[k][1]));
      X.sort((p, q) => p - q);
      for (let i = 0; i + 1 < X.length; i += 2) for (let q = max(0, ceil(X[i] * Q - .5)); q <= min(this.w - 1, floor(X[i + 1] * Q - .5)); q++) if (f(j * this.w + q) === false) return false;
    }
    return true;
  }
  fill(P, v) { this.span(P, i => { this.d[i] = v; }); }
  rim(P, r, v) { for (const [x, y] of walk(P, .08)) for (let j = floor((y - r) * Q); j <= (y + r) * Q; j++) for (let i = floor((x - r) * Q); i <= (x + r) * Q; i++) if (i >= 0 && j >= 0 && i < this.w && j < this.h && hypot((i + .5) / Q - x, (j + .5) / Q - y) <= r) this.d[j * this.w + i] = v; }
}
const walk = (P, st = .15) => { const o = [P[0]]; for (let i = 1; i < P.length; i++) { const [a, b] = [P[i - 1], P[i]], n = max(1, ceil(hypot(b[0] - a[0], b[1] - a[1]) / st)); for (let k = 1; k <= n; k++) o.push([mix(a[0], b[0], k / n), mix(a[1], b[1], k / n)]); } return o; };
const thin = P => { const o = [P[0]]; for (let i = 1; i < P.length - 1; i++) { const a = o[o.length - 1], b = P[i], c = P[i + 1], L = hypot(c[0] - a[0], c[1] - a[1]); if (L > 6 || abs((b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0])) / (L || 1) > .012) o.push(b); } o.push(P[P.length - 1]); return o; };
const runs = (P, key, minLen = .35) => {                                 // cut a line wherever key() changes; null = no ink
  const o = []; let cur = [], k0 = null; const end = () => { if (cur.length > 1 && cur.slice(1).reduce((a, p, i) => a + hypot(p[0] - cur[i][0], p[1] - cur[i][1]), 0) >= minLen) o.push([k0, thin(cur)]); cur = []; };
  for (const p of walk(P)) { const k = key(p[0], p[1]); if (k !== k0) { end(); k0 = k; } if (k !== null) cur.push(p); } end(); return o;
};

// ==== 1. THE PICTURE ON THE BOX: an engraved alpine lake, in its own millimetres ==========
const CELL = 16.5, COLS = 14, ROWS = 15, PW = COLS * CELL, PH = ROWS * CELL;
const SHORE = 176, BANK = 229;
const art = [], front = new Sheet(PW, PH); let z = 0;                    // painter's order
const layer = P => { z++; if (P) front.fill(P, z); return z; };
const pen = (c, pts, k = z) => art.push({ c, pts, k });

// sky: level ruled lines, tightest at the top, carved by clouds
const puffs = [];
const cloud = (x, y, w, h, n) => { for (let i = 0; i < n; i++) { const t = (i + .5) / n, u = 2 * t - 1, r = h * (.34 + .5 * (1 - u * u)) * rr(.8, 1.15); puffs.push([x + u * w / 2, y - r * .55, r, y]); } for (let i = 0; i < n * .8; i++) { const u = rr(-.55, .5), r = h * rr(.3, .48); puffs.push([x + u * w / 2, y - h * (1 - abs(u)) * rr(.5, 1), r, y]); } };
cloud(172, 76, 96, 23, 8); cloud(66, 112, 62, 12, 6); cloud(38, 36, 46, 8, 5); cloud(224, 122, 44, 9, 5);
const inCloud = (x, y) => puffs.some(p => y < p[3] + .5 * nz(x / 6, p[3]) && hypot(x - p[0], y - p[1]) < p[2]);
for (let y = 1.1, i = 0; y < 185; y += mix(.66, 1.55, smooth(10, 165, y)), i++) {
  const P = []; for (let x = 0; x <= PW; x += 1) P.push([x, y + .1 * nz(x / 22, y * 3)]);
  const lift = smooth(70, 170, y) * .9 - .62;
  for (const [, q] of runs(P, (x, yy) => inCloud(x, yy) || nz(x / 15, i * 7.7) < lift - .25 ? null : 1)) pen('blue', q, 0);
}
// the flat grey-blue bellies of the clouds
for (const y0 of [76, 112, 36, 122]) for (let k = 0; k < 4; k++) { const y = y0 - 1.5 - k * 1.5; for (const [, q] of runs([[0, y], [PW, y]], (x, yy) => inCloud(x, yy) && inCloud(x, yy - 3) && nz(x / 7, y * 2) > -.1 + k * .16 ? 1 : null, 1.5)) pen('blue', q, 0); }

// mountains: a height field seen from the lake, lit from the left
const ridged = (x, y) => { let a = 1, f = 1, v = 0, n = 0, w = 1; for (let o = 0; o < 5; o++) { let r = 1 - abs(nz(x * f + o * 17, y * f - o * 9)); r *= r * w; w = clamp(r * 1.6); v += r * a; n += a; a *= .5; f *= 2.05; } return v / n; };
const alps = (spec) => {
  const k = layer(), { x0, x1, hgt, d0, d1, pitch, seed } = spec, nx = round((x1 - x0) * 4), sky = new Float64Array(nx + 1).fill(SHORE + 2), tone = new Map();
  const hf = (x, d) => { const e = hgt(x, d); return e * (.28 + 1.0 * ridged(x / 62 + seed, d / 62)); };
  for (let i = 0; i <= nx; i++) { const x = x0 + i / 4; let top = SHORE + 1;
    for (let d = d0; d < d1; d += .35) { const h = hf(x, d), y = SHORE - h - (d - d0) * .1;
      if (y < top) { const gx = (hf(x + .5, d) - hf(x - .5, d)), gd = (hf(x, d + .5) - hf(x, d - .5)); const l = (.78 * gx + .28 * gd + .42) / sqrt(1 + gx * gx + gd * gd);
        for (let j = floor(y * 4); j <= floor(top * 4); j++) { const key = j * 4096 + i; if (!tone.has(key)) tone.set(key, [l, h]); } top = y; } }
    sky[i] = top; }
  const line = [...sky].map((y, i) => [x0 + i / 4, y]); front.fill([[x0, SHORE], ...line, [x1, SHORE]], k);
  const T = (x, y) => tone.get(floor(y * 4) * 4096 + round((x - x0) * 4)) ?? [1, 0];
  const a = spec.ang, L = 400;                                           // one direction of hatch; the facets do the drawing
  for (let o = -L; o < L; o += pitch) for (const [lv, c] of [[0, 'ink'], [1, 'ink']]) {
    if (lv && (round(o / pitch) & 1)) continue;
    const off = o + (lv ? pitch / 2 : 0), ca = cos(a), sa = sin(a), P = [[PW / 2 - sa * off - ca * L, SHORE / 2 + ca * off - sa * L], [PW / 2 - sa * off + ca * L, SHORE / 2 + ca * off + sa * L]];
    for (const [, q] of runs(P, (x, y) => { if (x < x0 || x > x1 || front.at(x, y) !== k) return null; const [l, h] = T(x, y), snow = h > spec.snow + 7 * nz(x / 7, y / 7); return l < (lv ? -.12 : snow ? .1 : .42) ? 1 : null; }, .7)) pen(c, q, k);
  }
  pen('ink', line, k); 
};
const bump = (x, c, w, h) => h * Math.exp(-(((x - c) / w) ** 2));
alps({ x0: 0, x1: PW, seed: 3.1 + SEED, d0: 0, d1: 90, pitch: .8, ang: 1.05, snow: 44, hgt: (x, d) => (18 + bump(x, 138, 38, 78) + bump(x, 214, 30, 46) + bump(x, 44, 36, 40)) * smooth(-10, 55, d) });

// forest: conifers, back to front, each one hiding what is behind it
const fir = (x, y, h, c = 'green') => {
  const w = h * rr(.17, .23), k = layer([[x, y - h], [x + w * 1.05, y - h * .06], [x, y + .3], [x - w * 1.05, y - h * .06]]);
  const n = max(4, round(h / 1.0)), lean = rr(-.02, .02) * h;
  const P = []; for (let i = 0; i <= n; i++) { const t = i / n, q = w * t ** .85 * rr(.8, 1.2), yy = y - h + t * h * .95; P.push([x + lean * (1 - t) + (i & 1 ? q : -q), yy + (i & 1 ? .25 : 0)]); } pen(c, P, k);
  pen(c, [[x + lean, y - h - .4], [x, y]], k); if (h > 6) for (let i = 2; i < n; i++) { const t = i / n, q = w * t; pen(c, [[x + .1, y - h + t * h * .95 - .5], [x + q * .8, y - h + t * h * .95 + .2]], k); }
};
const hill = (top, base, n, h0, h1) => { const T = []; for (let i = 0; i < n; i++) { const x = rr(-3, PW + 3), a = top(x); if (a < base) T.push([x, mix(a, base, R() ** .8)]); } T.sort((p, q) => p[1] - q[1]); for (const [x, y] of T) fir(x, y, mix(h0, h1, clamp((y - 150) / 26)) * rr(.75, 1.25)); };
const wood = x => SHORE - 3 - 17 * smooth(90, 0, x) - 15 * smooth(150, 235, x) - 3 - 3.5 * nz(x / 30, 50);
{ const k = layer(); const P = []; for (let x = 0; x <= PW; x++) P.push([x, wood(x) - 1]); front.fill([[0, SHORE], ...P, [PW, SHORE]], k); }
hill(wood, SHORE - 1.5, 900, 4.2, 7);

// the village: a church and five roofs, all red
const house = (x, y, w, h, r, side = 1) => {
  const k = layer([[x, y], [x, y - h], [x + w * .28, y - h - r], [x + w * .86, y - h - r], [x + w, y - h], [x + w, y]]), g = x + w * .5;
  const roof = [[x + w * .28, y - h - r], [x + w * .86, y - h - r], [x + w + .5, y - h + .3], [g, y - h + .3]];
  pen('red', [...roof, roof[0]], k); for (let t = .45; t < r; t += .45) pen('red', [[mix(roof[0][0], g, t / r) + .1, y - h - r + t], [mix(roof[1][0], x + w, t / r), y - h - r + t]], k);
  pen('ink', [[x - .4, y - h + .3], [x + w * .28, y - h - r]], k); pen('ink', [[x, y - h], [x, y], [x + w, y], [x + w, y - h + .5]], k); pen('ink', [[g, y - h + .4], [g, y]], k);
  for (let q = g + 1.1; q < x + w - .7; q += 1.5) { pen('ink', [[q, y - h * .7], [q, y - h * .35]], k); pen('ink', [[q + .35, y - h * .7], [q + .35, y - h * .35]], k); }
  for (let q = x + .6; q < g; q += .55) pen('ink', [[q, y - h * .9], [q, y - .2]], k);
};
const church = (x, y) => {
  house(x + 3.4, y, 11, 4.4, 4); const k = layer([[x, y], [x, y - 12], [x + 2, y - 23], [x + 4, y - 12], [x + 4, y]]);
  pen('red', [[x - .4, y - 12], [x + 2, y - 23], [x + 4.4, y - 12], [x - .4, y - 12]], k); for (let t = 1; t < 11; t += .5) pen('red', [[x + 2 + .05 * t, y - 23 + t], [x + 2 + .2 * t, y - 23 + t]], k);
  pen('ink', [[x, y - 12], [x, y], [x + 4, y], [x + 4, y - 12]], k); for (let q = .5; q < 1.9; q += .5) pen('ink', [[x + q, y - 11.6], [x + q, y - .2]], k); pen('ink', [[x + 2, y - 23], [x + 2, y - 25.2]], k); pen('ink', [[x + 1.3, y - 24.5], [x + 2.7, y - 24.5]], k);
  pen('ink', [[x + 2.6, y - 8.6], [x + 2.6, y - 10], [x + 3.2, y - 10], [x + 3.2, y - 8.6], [x + 2.6, y - 8.6]], k);
};
house(72, SHORE - 4.2, 8, 3.4, 2.6); house(110, SHORE - 3.6, 8, 3.2, 2.6); church(88, SHORE - 2); house(64, SHORE - .6, 9, 3.8, 3); house(106, SHORE - .6, 9.5, 3.8, 3); house(121, SHORE - .4, 8, 3.4, 2.7);

// the lake: every stroke level; its colour is whatever stands above it, upside down
const key = new Sheet(PW, SHORE), code = { blue: 1, ink: 2, green: 3, red: 4 };
for (const a of art) for (const [, q] of runs(a.pts, (x, y) => y < SHORE && front.at(x, y) <= a.k ? 1 : null)) key.rim(q, a.c === 'green' || a.c === 'red' ? .5 : .28, code[a.c]);
const LAKE = layer([[0, SHORE], [PW, SHORE], [PW, PH], [0, PH]]);
const bank = x => BANK + 4 * nz(x / 50, 7) + 5 * smooth(150, 0, x) * -1 + 3;
pen('ink', [[0, SHORE], [PW, SHORE]]);
for (let y = SHORE + 1, i = 0; y < PH; y += mix(.72, 1.25, (y - SHORE) / 60), i++) {
  const t = (y - SHORE) / (BANK - SHORE), P = [[0, y], [PW, y]], rip = x => x + (1 + 5 * t) * nz(x / 18, i * 3.3);
  for (const [k, q] of runs(P, (x, yy) => { const src = key.at(clamp(rip(x), 0, PW - .1), SHORE - (y - SHORE) * 1.55 - .2); if (nz(x / 9, i * 5.1) < -.5 + .5 * t) return null; return src >= 3 ? src : src === 2 ? 2 : nz(x / 24, i * 2.3) > .12 - .2 * t ? 1 : null; }, 1.1)) pen(['', 'blue', 'ink', 'green', 'red'][k], q);
}
// one red sail, drawn small enough to live on a single piece
const BX = 9, BY = 12, bx = (BX + .5) * CELL, by = (BY + .5) * CELL + 2.6;
{ const k = layer([[bx - 5.4, by - .2], [bx - .2, by - 10.6], [bx + 4.6, by - .4], [bx + 4.4, by + 2], [bx - 3.6, by + 2]]);
  const sail = (a, b, c) => { pen('red', [a, b, c, a], k); for (let t = .05; t < 1; t += .045) pen('red', [[mix(a[0], b[0], t), mix(a[1], b[1], t)], [mix(a[0], c[0], t), mix(a[1], c[1], t)]], k); };
  sail([bx, by - 10.2], [bx, by - .6], [bx + 4.3, by - .6]); sail([bx - .6, by - 9], [bx - .6, by - .6], [bx - 4.4, by - .6]);
  pen('ink', [[bx - 5, by], [bx + 5, by], [bx + 3.8, by + 1.7], [bx - 3.6, by + 1.7], [bx - 5, by]], k); for (const q of [.45, .9, 1.3]) pen('ink', [[bx - 4.6 + q * .6, by + q], [bx + 4.6 - q * .6, by + q]], k); pen('ink', [[bx - .3, by - 11], [bx - .3, by]], k); }

// the near bank: grass, poppies, a fence, and two big firs to frame it
const BK = layer(); { const P = []; for (let x = 0; x <= PW; x++) P.push([x, bank(x)]); front.fill([[0, PH], ...P, [PW, PH]], BK); }
for (let y = BANK - 4, r = 0; y < PH + 3; y += 1.15, r++) for (let x = rr(0, 1); x < PW; x += rr(.7, 1.5)) { if (y < bank(x) - .2 || nz(x / 13, y / 5) < -.28) continue; const h = rr(1.3, 2.8), l = .9 * nz(x / 25, y / 12) + rr(-.3, .3); pen('green', [[x, y], [x + l * .4, y - h * .6], [x + l * 1.2, y - h]]); }
for (let i = 0; i < 46; i++) { const x = rr(46, PW - 3), y = rr(bank(x) + 2, PH - 2); if (nz(x / 20, y / 9 + 30) < -.15) continue; const r = rr(.55, .95), P = []; layer([[x - 1.2, y - 1.2], [x + 1.2, y - 1.2], [x + 1.2, y + 1.2], [x - 1.2, y + 1.2]]); for (let a = 0; a < 15; a++) P.push([x + r * (1 - a / 16) * cos(a * 1.05), y + r * (1 - a / 16) * sin(a * 1.05)]); pen('red', P); }
// the framing firs are drawn bough by bough: a drooping spine and the needles hanging off it
const bigFir = (x, y, h, w) => {
  const B = []; for (let d = 3, i = 0; d < h * .94; i++) { const t = d / h; for (const sd of [-1, 1]) B.push([d + rr(-.5, .5), sd, w * (t ** .8) * rr(.72, 1.12) + .6]); d += mix(1.7, 4.3, t); }
  const tip = ([d, sd, q]) => [x + sd * q, y - h + d + q * .42], side = sd => B.filter(b => b[1] === sd).flatMap(b => { const [u, v] = tip(b); return [[u, v], [x + sd * b[2] * .62, v + 1.2]]; });
  const k = layer([[x, y - h - 1], ...side(1), [x + 1, y - h * .05], [x - 1, y - h * .05], ...side(-1).reverse()]);
  pen('green', [[x, y - h - 1.5], [x, y - h * .9]], k);
  for (const q of [-.8, -.3, .3, .8]) pen('green', [[x + q, y - h * .09], [x + q * 1.3, y]], k);
  for (const [d, sd, q] of B) { const y0 = y - h + d, P = []; for (let i = 0; i <= 12; i++) { const u = i / 12; P.push([x + sd * q * u, y0 + q * (.62 * u - .2 * u * u * u)]); } pen('green', P, k);
    for (let u = .5; u < q; u += sd > 0 ? .5 : .78) { const a = u / q, yy = y0 + q * (.62 * a - .2 * a ** 3), l = (1.1 + 2.3 * sin(PI * clamp(a * .8 + .15))) * rr(.7, 1.2) * clamp(q / 7, .45, 1); pen('green', [[x + sd * u, yy], [x + sd * (u + l * .35), yy + l]], k); } }
};
bigFir(37, PH - 7, 84, 13.5); bigFir(14, PH - 3, 122, 19);

// ==== 2. THE CUT ===================================================================
const V = (i, j) => [i * CELL + (i && i < COLS ? 1.5 * nz(i * 3.3, j * 2.1) : 0), j * CELL + (j && j < ROWS ? 1.5 * nz(i * 2.7 + 90, j * 3.1) : 0)];
const bez = (a, b, c, d, n = 9) => Array.from({ length: n }, (_, i) => { const t = (i + 1) / n, u = 1 - t; return [0, 1].map(k => u * u * u * a[k] + 3 * u * u * t * b[k] + 3 * u * t * t * c[k] + t * t * t * d[k]); });
const knob = () => {
  const c = rr(.45, .55), h = rr(.9, 1.1), w = rr(.9, 1.12), sk = rr(-.03, .03), g = rr(-.05, .02), up = R() < .5 ? 1 : -1;
  const p = (x, y) => [c + (x - .5) * w + sk * y * 3, y * h];
  return [[0, 0], ...bez([0, 0], [.18, g], p(.47, -.07), p(.425, .045)), ...bez(p(.425, .045), p(.40, .1), p(.335, .1), p(.335, .175)), ...bez(p(.335, .175), p(.335, .25), p(.42, .285), p(.5, .285)), ...bez(p(.5, .285), p(.58, .285), p(.665, .25), p(.665, .175)), ...bez(p(.665, .175), p(.665, .1), p(.60, .1), p(.575, .045)), ...bez(p(.575, .045), p(.53, -.07), [.82, -g], [1, 0])].map(([x, y]) => [x, y * up]);
};
const lay = (A, B, K) => { const dx = B[0] - A[0], dy = B[1] - A[1]; return K.map(([t, h]) => [A[0] + dx * t - dy * h, A[1] + dy * t + dx * h]); };
const Hz = {}, Vt = {};
for (let j = 0; j <= ROWS; j++) for (let i = 0; i < COLS; i++) Hz[i + ',' + j] = lay(V(i, j), V(i + 1, j), j && j < ROWS ? knob() : [[0, 0], [1, 0]]);
for (let i = 0; i <= COLS; i++) for (let j = 0; j < ROWS; j++) Vt[i + ',' + j] = lay(V(i, j), V(i, j + 1), i && i < COLS ? knob() : [[0, 0], [1, 0]]);
// the boat's piece gets four outward tabs, so no socket bites into the sail
for (const [D, k, want] of [[Hz, `${BX},${BY}`, -1], [Hz, `${BX},${BY + 1}`, 1], [Vt, `${BX},${BY}`, 1], [Vt, `${BX + 1},${BY}`, -1]]) {
  const e = D[k], a = e[0], b = e[e.length - 1], L = hypot(b[0] - a[0], b[1] - a[1]), n = [-(b[1] - a[1]) / L, (b[0] - a[0]) / L], h = p => (p[0] - a[0]) * n[0] + (p[1] - a[1]) * n[1];
  if (Math.sign(h(e[floor(e.length / 2)])) !== want) D[k] = e.map(p => [p[0] - 2 * h(p) * n[0], p[1] - 2 * h(p) * n[1]]);
}
const rev = P => [...P].reverse(), pieces = [], grid = {};
const cut = new Sheet(PW, PH, -1);
for (let j = 0; j < ROWS; j++) for (let i = 0; i < COLS; i++) {
  const P = [...Hz[i + ',' + j], ...Vt[i + 1 + ',' + j].slice(1), ...rev(Hz[i + ',' + (j + 1)]).slice(1), ...rev(Vt[i + ',' + j]).slice(1)];
  const p = { id: pieces.length, i, j, P, c: [(i + .5) * CELL, (j + .5) * CELL], ink: [], land: 0 }; pieces.push(p); grid[i + ',' + j] = p; cut.fill(P, p.id);
}
for (const e of [...Object.values(Hz), ...Object.values(Vt)]) cut.rim(e, .34, -1);
for (const a of art) for (const [id, q] of runs(a.pts, (x, y) => { if (front.at(x, y) > a.k) return null; const c = cut.at(x, y); return c < 0 ? null : c; })) { pieces[id].ink.push([a.c, q]); if (a.c !== 'blue') pieces[id].land += q.length; }

// ==== 3. THE TABLE ==================================================================
const OX = (W - PW) / 2, OY = H - 22 - PH;
const edge = p => !p.i || !p.j || p.i === COLS - 1 || p.j === ROWS - 1, nb = p => [[1, 0], [-1, 0], [0, 1], [0, -1]].map(([a, b]) => grid[p.i + a + ',' + (p.j + b)]).filter(Boolean);
const boat = grid[BX + ',' + BY];
// the easy parts are done: edges, everything with a landmark on it, and what has crept in from the sides
for (const p of pieces) p.done = edge(p) || p.land > 4 || p.j >= 9;
for (let k = 0; k < 11; k++) { const f = pieces.filter(p => !p.done && nb(p).filter(q => q.done).length >= 1 + (R() < .6)); const p = f[floor(R() * f.length)]; if (p) p.done = true; }
boat.done = false;
const loose = pieces.filter(p => !p.done);
const top = new Sheet(W, H), shade = new Sheet(W, H), ink = { blue: [], green: [], red: [], grey: [], ink: [] };
const put = (p, f) => { p.f = f; p.T = p.P.map(f); top.fill(p.T, p.id + 1); shade.fill(p.T.map(([x, y]) => [x + .9, y + 1.15]), 1); };
const home = ([x, y]) => [x + OX, y + OY];
for (const p of pieces) if (p.done) put(p, home);
const busy = new Sheet(W, H); for (const p of pieces) if (p.done) { busy.fill(p.T, 1); busy.rim([...p.T, p.T[0]], 1.5, 1); }
const M = 16;
const tryPut = (set, tries, where) => {
  const c = [0, 1].map(k => set.reduce((a, p) => a + p.c[k], 0) / set.length);
  for (let t = 0; t < tries; t++) {
    const [x, y, a] = where(t / tries), ca = cos(a), sa = sin(a), f = ([u, v]) => [x + (u - c[0]) * ca - (v - c[1]) * sa, y + (u - c[0]) * sa + (v - c[1]) * ca];
    const T = set.map(p => p.P.map(f)); if (T.some(P => P.some(([u, v]) => u < M || v < M || u > W - M || v > H - M))) continue;
    if (!T.every(P => P.every(([u, v]) => busy.at(u, v) === 0) && busy.span(P, i => busy.d[i] === 0))) continue;
    set.forEach((p, i) => { put(p, f); busy.fill(T[i], 1); busy.rim([...T[i], T[i][0]], 1.2, 1); }); return true;
  } return false;
};
const anywhere = () => [rr(M, W - M), rr(M, OY + 9.5 * CELL), rr(-PI, PI)];
tryPut([boat], 4000, () => [rr(210, 262), rr(40, 90), 2.5]);
const rest = new Set(loose.filter(p => p !== boat));
// a few have found each other already
for (const n of [4, 3, 2, 2]) { const L = [...rest], a = L[floor(R() * L.length)], g = [a]; while (g.length < n) { const f = g.flatMap(nb).filter(q => rest.has(q) && !g.includes(q)); if (!f.length) break; g.push(f[floor(R() * f.length)]); } if (tryPut(g, 4000, anywhere)) g.forEach(p => rest.delete(p)); }
let fail = 0; for (const p of rest) if (!tryPut([p], 20000, anywhere)) fail++;
console.log({ pieces: pieces.length, done: pieces.length - loose.length, loose: loose.length, fail });

for (const p of pieces) { if (!p.T) continue;
  const on = (x, y) => top.at(x, y) === p.id + 1 ? 1 : null;
  for (const [c, q] of p.ink) ink[c].push(q.map(p.f));
}
// cut lines: one pass each, grey inside the finished part
const near = (p, q) => q && q.T && hypot(p.f(q.c)[0] - q.f(q.c)[0], p.f(q.c)[1] - q.f(q.c)[1]) < .01;
for (const p of pieces) { if (!p.T) continue; const g = (a, b) => grid[p.i + a + ',' + (p.j + b)];
  for (const [e, q, own] of [[Hz[p.i + ',' + p.j], g(0, -1), 0], [Vt[p.i + ',' + p.j], g(-1, 0), 0], [Hz[p.i + ',' + (p.j + 1)], g(0, 1), 1], [Vt[p.i + 1 + ',' + p.j], g(1, 0), 1]]) { const j = near(p, q); if (j && !own) continue; ink[j ? 'grey' : 'ink'].push(e.map(p.f)); } }
// shadow on the table
for (let o = -H; o < W; o += .5) for (const [, q] of runs([[o, 0], [o + H, H]], (x, y) => shade.at(x, y) === 1 && top.at(x, y) === 0 ? 1 : null, .3)) ink.ink.push(q);

// ==== 4. THE PLATES ================================================================
const PENS = { grey: ['#9aa0a6', .25], blue: ['#2b6cc4', .35], green: ['#2f6b4a', .3], red: ['#d8412f', .35], ink: ['#1f2a44', .3] };
const PAPER = '#fbf9f3'; let n = 0; const all = [];
for (const [c, [hex, w]] of Object.entries(PENS)) {
  const lines = orderPlot({ width: W * S, height: H * S, lines: ink[c].map(q => ({ layer: c, points: q.map(([x, y]) => ({ x: x * S, y: y * S })) })) }).lines;
  const svg = toSVG({ lines, width: W * S, height: H * S }, { strokeColor: hex, strokeWidth: w * S, physicalWidth: W + 'mm', physicalHeight: H + 'mm', includeBackground: false });
  writeFileSync(join(out, `artwork-layer-${++n}-${c}.svg`), svg); all.push(svg);
  console.log(c, lines.length, (ink[c].reduce((a, q) => a + q.slice(1).reduce((b, p, i) => b + hypot(p[0] - q[i][0], p[1] - q[i][1]), 0), 0) / 1000).toFixed(1) + ' m');
}
const body = t => t.slice(t.indexOf('>', t.indexOf('<svg')) + 1, t.lastIndexOf('</svg>')), head = all[0].slice(0, all[0].indexOf('>', all[0].indexOf('<svg')) + 1);
writeFileSync(join(out, 'artwork-composite.svg'), `${head}\n<rect width="${W * S}" height="${H * S}" fill="${PAPER}"/>${all.map(body).join('\n')}</svg>\n`);
```

## Wishes

- A `jigsaw` layer in the stack: cut any finished drawing into pieces, leave some out, and
  scatter them without overlaps. The cut and the scatter here (parts 2 and 3 of the
  script) do not care what the picture is.
- A public painter's-order clip in core ("keep this stroke only where nothing nearer
  covers it"). This script had to build its own.
