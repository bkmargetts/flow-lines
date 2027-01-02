# Mostly Aimed at Twenty

*Five pens on warm cream paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> The dartboard came down this morning. It went up in 1974, the same week as the
> wallpaper.
>
> Where it hung, the wall is still the colour somebody chose. Everywhere else is
> everybody who missed.
>
> They were mostly aiming at twenty.

From across the room this is an orange sun on a tired wall. Closer, the sun turns out to
be wallpaper that has been kept out of the light, and the black specks around it are
holes. Nobody has drawn the board, but you can read it from them: a torn crown above,
where treble twenty would be, and a second thick patch at the lower left, for
the people who preferred sixteen and nineteen. There is hardly anything on the right.

Then there is the light switch.

The bright paper and the faded paper are the same drawing. Inside the circle every line
is inked. Outside, only every second or third line survives, in two paler pens. Whoever
hung the board put the screw exactly through the middle of a flower.

**True scale.** The wall is drawn at 42 % of life size: a 451 mm board, an 86 mm switch
plate, a 530 mm roll of wallpaper, holes as wide as a dart point. The misses are simulated, not
placed. Imagined players of mixed ability throw at the targets people really aim for, and
only the throws that clear the board mark the wall. This seed took 68,868 throws to leave
1,900 misses on the sheet, which show as 1,673 holes because some landed in old ones. The dart in the
switch was placed by hand. It had to be.

**The cull.** The first version had a fussy, crumbled tear, bald patches in the wallpaper
that looked like printing faults, and no screw. The pattern was moved so that the screw
lands in a flower, and the wallpaper joint was moved so that it stops cutting one in half.
Three seeds were compared. Seed 20 won for its tear, and because it is seed 20.

## Materials

| | Colour | Suggested | Width |
|---|---|---|---|
| Paper | warm cream `#f6eedf` | smooth hot-press cotton, 300 gsm, 297 × 420 mm | |
| Pen 1, peach | faded peach `#e3b392` | pigment fineliner or refillable pen with diluted orange ink | 0.35 mm |
| Pen 2, taupe | warm taupe `#b39c86` | pigment fineliner, warm grey | 0.3 mm |
| Pen 3, mustard | mustard `#e0a11b` | pigment fineliner, ochre yellow | 0.4 mm |
| Pen 4, orange | 1974 orange `#e2521c` | pigment fineliner, red-orange | 0.4 mm |
| Pen 5, brown | chocolate `#4a2618` | pigment fineliner, dark sepia | 0.3 mm |

Use pigment inks: this piece would be the wrong one to let fade. Keep the orange at 0.4 mm
or finer. Its lines are 0.44 mm apart, and the thin slivers of paper between them make it
glow.

## Process

1. Tape the sheet down on all four edges and leave it there for all five pens. There are
   no registration marks: the layers line up because the paper and page origin do not move.
2. Plot `artwork-layer-1-peach.svg`: the faded flowers.
3. Plot `artwork-layer-2-taupe.svg`: the faded stripes, the wallpaper joint and the dust
   along the rim of the board.
4. Plot `artwork-layer-3-mustard.svg`. Let it dry for five minutes.
5. Plot `artwork-layer-4-orange.svg`, including the dart's flights. Let it dry for fifteen
   minutes: this is the heaviest ink on the sheet.
6. Plot `artwork-layer-5-brown.svg` last: bright stripes, tear, holes, switch, dart and
   shadows.
7. Leave the sheet for an hour before lifting the tape.

**By hand, recommended.** Lay the finished sheet face up on a cork mat and push a real
dart or a 1 mm awl through as many of the brown dots as you have patience for. Start with
the crown. Do not prick anything inside the circle.

**Presentation.** Float mount in a dark brown frame, with a 5 mm spacer so the pricked
holes cast small shadows. No window mat. Title in pencil on the back.

## Plot settings

- A3 portrait, 297 × 420 mm, plotted at 100 %. The drawing stays 15 mm inside every edge.
- Pen-down travel: peach 42.2 m in 3,081 strokes, taupe 25.8 m in 1,345, mustard 9.6 m in
  862, orange 26.3 m in 1,048, brown 27.1 m in 2,489.
- Strokes are already ordered to cut pen-up travel. Do not merge paths in the plotter
  software.
- `artwork-composite.svg` is all five layers on a paper-coloured background, for viewing
  only. Do not plot it.
- It has not been test-plotted.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script below as
`make.mjs` anywhere and run:

```sh
node make.mjs . out 20
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1700
```

It takes about five seconds. Two runs gave byte-identical files. No repo code is changed.
The composition is drawn in the script; the core package supplies the noise, the blur, the
contour tracing that fills the wallpaper, the stroke ordering and the SVG export.

```js
// node make.mjs <repoRoot> <outDir> [seed]
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { orderPlot, toSVG, createNoise, traceIsoContours, gaussianBlur } = await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

const W = 297, H = 420, S = 10, M = 15, SEED = +(process.argv[4] ?? 20);   // S: svg units per mm
let s = SEED; const R = () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296;
for (let i = 0; i < 9; i++) R();
const { hypot, cos, sin, atan2, PI, min, max, abs, floor, ceil, sqrt, round, log } = Math;
const rr = (a, b) => a + (b - a) * R(), mix = (a, b, t) => a + (b - a) * t;
const gauss = () => sqrt(-2 * log(1 - R())) * cos(2 * PI * R());
const noise = createNoise({ seed: SEED }), nz = (x, y) => noise.noise2D(x, y);

// ---- the wall, in true proportion: every real millimetre is K on paper ----
const K = .42, BX = 139, BY = 163, BR = 225.5 * K;                         // a dartboard is 451 mm across
const ink = { peach: [], taupe: [], mustard: [], orange: [], brown: [] };

// ---- a raster that remembers what covers the wallpaper ----
const Q = 10, GW = W * Q, GH = H * Q, top = new Uint8Array(GW * GH);
const PAPERED = 0, BARE = 1, HOLE = 2, PLATE = 3, DART = 4, SHADE = 5;
const at = (x, y) => { const i = floor(x * Q), j = floor(y * Q); return i < 0 || j < 0 || i >= GW || j >= GH ? 9 : top[j * GW + i]; };
const disc = (x, y, r, v) => { for (let j = max(0, floor((y - r) * Q)); j <= min(GH - 1, (y + r) * Q); j++) for (let i = max(0, floor((x - r) * Q)); i <= min(GW - 1, (x + r) * Q); i++) if (hypot((i + .5) / Q - x, (j + .5) / Q - y) <= r) top[j * GW + i] = v; };
const fill = (P, v, only) => { const ys = P.map(p => p[1]); for (let j = max(0, floor(min(...ys) * Q)); j <= min(GH - 1, ceil(max(...ys) * Q)); j++) { const y = (j + .5) / Q, X = []; for (let i = 0, k = P.length - 1; i < P.length; k = i++) if ((P[i][1] > y) !== (P[k][1] > y)) X.push(P[k][0] + (P[i][0] - P[k][0]) * (y - P[k][1]) / (P[i][1] - P[k][1])); X.sort((a, b) => a - b); for (let i = 0; i + 1 < X.length; i += 2) for (let q = max(0, ceil(X[i] * Q - .5)); q <= min(GW - 1, floor(X[i + 1] * Q - .5)); q++) if (only === undefined || only.includes(top[j * GW + q])) top[j * GW + q] = v; } };
const walk = (P, st = .12) => { const o = [P[0]]; for (let i = 1; i < P.length; i++) { const a = P[i - 1], b = P[i], n = max(1, ceil(hypot(b[0] - a[0], b[1] - a[1]) / st)); for (let k = 1; k <= n; k++) o.push([mix(a[0], b[0], k / n), mix(a[1], b[1], k / n)]); } return o; };
const len = P => P.slice(1).reduce((a, p, i) => a + hypot(p[0] - P[i][0], p[1] - P[i][1]), 0);
const thin = P => { const o = [P[0]]; for (let i = 1; i < P.length - 1; i++) { const a = o[o.length - 1], b = P[i], c = P[i + 1], L = hypot(c[0] - a[0], c[1] - a[1]); if (L > 3 || abs((b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0])) / (L || 1) > .012) o.push(b); } o.push(P[P.length - 1]); return o; };
const runs = (P, key, minLen = .5) => { const o = []; let cur = [], k0 = null; const end = () => { if (cur.length > 1 && len(cur) >= minLen) o.push([k0, thin(cur)]); cur = []; }; for (const p of walk(P)) { const k = key(p[0], p[1]); if (k !== k0) { end(); k0 = k; } if (k !== null) cur.push(p); } end(); return o; };
const ring = (x, y, r, n = 40, a0 = 0) => Array.from({ length: n + 1 }, (_, i) => [x + r * cos(a0 + i / n * 2 * PI), y + r * sin(a0 + i / n * 2 * PI)]);

// ==== 1. EVERYBODY WHO MISSED =======================================================
// Real millimetres from the bull. Each throw: pick a player, pick a target, miss by that player's spread.
const order = [20, 1, 18, 4, 13, 6, 10, 15, 2, 17, 3, 19, 7, 16, 8, 11, 14, 9, 12, 5];
const spot = (n, r) => { const a = order.indexOf(n) * PI / 10 - PI / 2; return [r * cos(a), r * sin(a)]; };
const holes = []; let thrown = 0;
const WANT = 1900;
while (holes.length < WANT) {
  thrown++;
  const p = R(), sd = p < .5 ? rr(14, 26) : p < .88 ? rr(28, 55) : p < .985 ? rr(60, 95) : rr(110, 210);
  const t = R(), [tx, ty] = t < .62 ? spot(20, 103) : t < .74 ? spot(19, 103) : t < .80 ? [0, 0] : t < .88 ? spot(20, 166) : t < .94 ? spot(16, 166) : t < .97 ? spot(8, 166) : spot(order[floor(R() * 20)], 166);
  const x = tx + gauss() * sd * .9, y = ty + gauss() * sd * 1.1 - sd * .12;
  if (hypot(x, y) < 229) continue;
  const px = BX + x * K, py = BY + y * K;
  if (px < M + 1 || py < M + 1 || px > W - M - 1 || py > H - M - 1) continue;
  holes.push([px, py]);
}
// the switch, and the dart that is still in it
const SX = 246, SY = 318, SW = 86 * K, TIP = [SX - 6.5, SY + 8.5];
for (let i = holes.length - 1; i >= 0; i--) if (abs(holes[i][0] - SX) < SW / 2 + 1.5 && abs(holes[i][1] - SY) < SW / 2 + 1.5) holes.splice(i, 1);

// where the holes join up, the paper has come away
const D = { width: W * 2, height: H * 2, data: new Float32Array(W * H * 4) };
for (const [x, y] of holes) D.data[floor(y * 2) * D.width + floor(x * 2)] += 1;
const dens = gaussianBlur(D, 4.2);
const outside = (x, y) => hypot(x - BX, y - BY) - BR;
const torn = { width: W * 2, height: H * 2, data: new Float32Array(W * H * 4) };
for (let j = 0; j < H * 2; j++) for (let i = 0; i < W * 2; i++) { const x = i / 2, y = j / 2, k = j * W * 2 + i; torn.data[k] = dens.data[k] * 100 + 1.0 * nz(x / 7, y / 7) + .45 * nz(x / 1.7, y / 1.7 + 50); }
const TEAR = 6.2;
const edges = traceIsoContours(torn, TEAR).map(P => P.map(p => [p.x / 2, p.y / 2])).filter(P => len(P) > 24);
for (const P of edges) fill(P, BARE, [PAPERED]);
for (let j = 0; j < GH; j++) for (let i = 0; i < GW; i++) if (top[j * GW + i] === BARE && outside(i / Q, j / Q) < .3) top[j * GW + i] = PAPERED;
for (const [x, y] of holes) if (at(x, y) !== BARE) disc(x, y, .95, HOLE);

// ==== 2. THE THINGS ON THE WALL ======================================================
const box = (x, y, w, h, r) => { const o = []; for (const [cx, cy, a] of [[x + w - r, y + r, -PI / 2], [x + w - r, y + h - r, 0], [x + r, y + h - r, PI / 2], [x + r, y + r, PI]]) for (let i = 0; i <= 8; i++) o.push([cx + r * cos(a + i * PI / 16), cy + r * sin(a + i * PI / 16)]); o.push(o[0]); return o; };
const x0 = SX - SW / 2, y0 = SY - SW / 2;
fill(box(x0 + 1.3, y0 + 1.8, SW, SW, 1.6).map(p => [p[0], p[1]]), SHADE, [PAPERED, BARE]);
fill(box(x0 - .4, y0 - .4, SW + .8, SW + .8, 2), PLATE);
// dart: t runs from point to tail, u across
const DA = 2.48, frame = a => ([t, u]) => [TIP[0] + t * cos(a) - u * sin(a), TIP[1] + t * sin(a) + u * cos(a)];
const sil = [[0, 0], [9, -.35], [10, -1.1], [12, -1.6], [27, -1.6], [29, -.9], [40, -.75], [44, -7.2], [55, -7.2], [58, -4.6], [58, 4.6], [55, 7.2], [44, 7.2], [40, .75], [29, .9], [27, 1.6], [12, 1.6], [10, 1.1], [9, .35], [0, 0]];
const dart = frame(DA), cast = frame(DA - .2);
fill(sil.map(cast), SHADE, [PAPERED, BARE, HOLE]);
const castOnPlate = new Uint8Array(GW * GH); { const keep = top.slice(); fill(sil.map(cast), 99, [PLATE]); for (let i = 0; i < keep.length; i++) if (top[i] === 99) castOnPlate[i] = 1; top.set(keep); }
fill(sil.map(dart), DART); for (const p of walk(sil.map(dart), .3)) disc(p[0], p[1], .35, DART);

const line = (c, P, ok) => { for (const [, q] of runs(P, (x, y) => ok(at(x, y), x, y) ? 1 : null, .25)) ink[c].push(q); };
const onPlate = a => a === PLATE;
for (const g of [0, .28]) line('brown', box(x0 + g, y0 + g, SW - 2 * g, SW - 2 * g, 1.5), onPlate);
line('brown', box(x0 + 1.6, y0 + 1.6, SW - 3.2, SW - 3.2, 1), onPlate);
line('brown', box(SX - 4.2, SY - 6.2, 8.4, 12.4, .7), onPlate); line('brown', box(SX - 3.3, SY - 5.2, 6.6, 10.4, .5), onPlate);
for (let y = SY + .6; y < SY + 5; y += .55) line('brown', [[SX - 3.3, y], [SX + 3.3, y]], onPlate);
for (const sx of [-12.6, 12.6]) { line('brown', ring(SX + sx, SY, 1.5), onPlate); const a = sx > 0 ? .5 : 1.9; line('brown', [[SX + sx - 1.2 * cos(a), SY - 1.2 * sin(a)], [SX + sx + 1.2 * cos(a), SY + 1.2 * sin(a)]], onPlate); }
const inPlate = (x, y) => abs(x - SX) < SW / 2 - .1 && abs(y - SY) < SW / 2 - .1;
for (const a of [.35, 1.35, 3.6, 4.6, 5.5]) { let [x, y] = TIP, h = a; const P = [[x, y]]; for (let i = 0; i < (a === 1.35 || a === 3.6 ? 40 : 7); i++) { h += rr(-.45, .45); h = mix(h, a, .3); x += 1.1 * cos(h); y += 1.1 * sin(h); if (!inPlate(x, y)) { P.push([x, y]); break; } P.push([x, y]); } line('brown', P, (k, x, y) => k === PLATE && inPlate(x, y)); }
// cast shadows: one hatch for everything
for (let o = -H; o < W; o += .55) for (const [, q] of runs([[o, 0], [o + H, H]], (x, y) => at(x, y) === SHADE || (at(x, y) === PLATE && castOnPlate[floor(y * Q) * GW + floor(x * Q)]) ? 1 : null, .3)) ink.brown.push(q);
// the dart itself
const D2 = (c, P) => ink[c].push(walk(P.map(dart), 2));
for (const g of [0, .12]) D2('brown', [[0, -g], [9.5, -g - .2]]); D2('brown', [[.5, .15], [9.5, .25]]);
D2('brown', [[9, -.35], [10, -1.1], [12, -1.6], [27, -1.6], [29, -.9], [29, .9], [27, 1.6], [12, 1.6], [10, 1.1], [9, .35]]);
for (let t = 12.4; t < 27; t += t > 16 && t < 23 ? .45 : 1.1) D2('brown', [[t, -1.5], [t, 1.5]]);
for (const u of [.8, 1.2]) D2('brown', [[11, u], [28, u]]);
D2('brown', [[29, -.75], [40, -.75]]); D2('brown', [[29, .75], [40, .75]]); for (const u of [.2, .5]) D2('brown', [[29, u], [40, u]]);
for (const q of [-1, 1]) { D2('brown', [[40, q * .75], [44, q * 7.2], [55, q * 7.2], [58, q * 4.6], [58, q * .3], [40, q * .3]]);
  for (let u = .8; u < 6.9; u += q > 0 ? .42 : .52) { const a = 40.3 + (u - .75) / 6.45 * 4, b = u > 4.6 ? 58 - (u - 4.6) * 1.15 : 58; D2('orange', [[a + .5, q * u], [b - .5, q * u]]); } }

// ==== 3. THE PAPER SOMEBODY CHOSE ====================================================
// An ogee, repeating on a true 530 mm roll; each shape is filled with lines parallel to its own edge.
const TW = 530 * K / 5, TH = 66, G = 5;                                    // G: raster cells per mm
const ogee = []; for (let i = 0; i <= 120; i++) { const y = (i / 120 - .5) * TH; ogee.push([TW / 4 * (1 + cos(2 * PI * y / TH)), y]); } for (let i = 119; i > 0; i--) ogee.push([-ogee[i][0], ogee[i][1]]);
const petals = (n, r, k, sq) => Array.from({ length: 240 }, (_, i) => { const a = i / 240 * 2 * PI - PI / 2, q = r * (k + (1 - k) * abs(cos(n / 2 * (a + PI / 2))) ** .7); return [q * cos(a), q * sin(a) * sq]; });
const field = P => { const w = ceil(TW * G) + 9, h = ceil(TH * G) + 9, data = new Float32Array(w * h); for (let j = 0; j < h; j++) for (let i = 0; i < w; i++) { const x = (i - (w - 1) / 2) / G, y = (j - (h - 1) / 2) / G; let d = 1e9, inn = false; for (let a = 0, b = P.length - 1; a < P.length; b = a++) { const [x1, y1] = P[b], [x2, y2] = P[a], dx = x2 - x1, dy = y2 - y1, t = max(0, min(1, ((x - x1) * dx + (y - y1) * dy) / (dx * dx + dy * dy || 1))); d = min(d, hypot(x - x1 - t * dx, y - y1 - t * dy)); if ((y1 > y) !== (y2 > y) && x < x1 + (y - y1) * (x2 - x1) / (y2 - y1)) inn = !inn; } data[j * w + i] = inn ? d : -d; }
  return { width: w, height: h, data, get: (x, y) => { const u = x * G + (w - 1) / 2, v = y * G + (h - 1) / 2, a = floor(u), b = floor(v); if (a < 0 || b < 0 || a >= w - 1 || b >= h - 1) return -9; const f = (p, q) => data[q * w + p]; return mix(mix(f(a, b), f(a + 1, b), u - a), mix(f(a, b + 1), f(a + 1, b + 1), u - a), v - b); } }; };
const contour = (F, d) => traceIsoContours(F, d).map(P => P.map(p => [(p.x - (F.width - 1) / 2) / G, (p.y - (F.height - 1) / 2) / G])).filter(P => len(P) > 1);
const fO = field(ogee), fA = field(petals(8, 9.6, .6, 1.3)), fB = field(petals(8, 5.0, .7, 1.2));
// [live pen, faded pen, line, keep this one when faded]
const motif = [];
const band = (F, a, b, live, old, pitch, keepN, ok) => { let i = 0; for (let d = a; d <= b + 1e-6; d += pitch, i++) for (const P of contour(F, d)) motif.push({ live, old, P, keep: i % keepN === 0, ok }); };
band(fO, .35, 2.35, 'brown', 'taupe', .4, 2);
band(fO, 3.1, 6.3, 'orange', 'peach', .44, 2);
band(fO, 7.1, 14, 'mustard', 'peach', .52, 3, (x, y) => fA.get(x, y) < -.7);
band(fA, .1, 3.2, 'orange', 'peach', .44, 2, (x, y) => fB.get(x, y) < -.6);
band(fB, .1, 5, 'brown', 'taupe', .4, 2, (x, y) => hypot(x, y) > 1.75);
const seams = [BX - 78, BX - 78 + 530 * K], roll = x => x < seams[0] ? 0 : x < seams[1] ? 1 : 2, slip = [1.7, 0, -1.2];
const live = (x, y) => { const a = atan2(y - BY, x - BX); return outside(x, y) + .35 * nz(a * 6, 3) + .15 * nz(a * 40, 9); };
for (let r = 0; r < 3; r++) for (let c = -3; c < 13; c++) for (let j = -1; j < 15; j++) {
  if ((c + j) % 2) continue;                                               // half-drop: every other column sits half a repeat down
  const X = BX + (c - 3) * TW / 2, Y = BY + (j - 5) * TH / 2;
  for (const m of motif) for (const [k, q] of runs(m.P.map(([x, y]) => [x + X, y + Y + slip[r]]), (x, y) => {
    if (x < M || y < M || x > W - M || y > H - M || roll(x) !== r || abs(x - seams[0]) < .25 || abs(x - seams[1]) < .25) return null;
    if (m.ok && !m.ok(x - X, y - Y - slip[r])) return null;
    const a = at(x, y); if (a !== PAPERED && a !== SHADE) return null;
    const e = live(x, y); if (e < 0) return m.live; return e < .7 || !m.keep ? null : m.old;
  }, .6)) ink[k].push(q);
}
for (const x of seams) if (x < W - M) for (const [, q] of runs([[x, M], [x, H - M]], (a, b) => at(a, b) === PAPERED && live(a, b) > .7 ? 1 : null)) ink.taupe.push(q);
// forty years of dust settled along the rim
for (let i = 0; i < 4; i++) for (const [, q] of runs(ring(BX, BY, BR + .75 + i * .5, 500), (x, y) => at(x, y) === PAPERED && live(x, y) > .5 && nz(atan2(y - BY, x - BX) * 3, i * 2) > -.5 + i * .3 ? 1 : null, 1)) ink.taupe.push(q);

// ==== 4. TEARS AND HOLES =============================================================
const lip = traceIsoContours(torn, TEAR + .75).map(P => P.map(p => [p.x / 2, p.y / 2])).filter(P => len(P) > 24);
for (const P of [...edges, ...lip]) for (const [, q] of runs(P, (x, y) => outside(x, y) > 1.6 && x > M && y > M && x < W - M && y < H - M && at(x, y) < HOLE && !holes.some(h => hypot(h[0] - x, h[1] - y) < .7) ? 1 : null, .8)) ink.brown.push(q);
const pricked = [];                                                        // a dart in an old hole leaves no new mark
for (const [x, y] of holes) { const a = at(x, y); if ((a !== BARE && a !== HOLE) || pricked.some(h => hypot(h[0] - x, h[1] - y) < .62)) continue; pricked.push([x, y]); const r = .48, P = []; for (let i = 0; i <= 26; i++) { const t = i / 26; P.push([x + r * min(1, t * 1.5) * .72 * cos(t * 15), y + r * min(1, t * 1.5) * .72 * sin(t * 15)]); } ink.brown.push(P); }
// what it hung from: one screw, which is also where the bull was
ink.brown.push(ring(BX, BY, 1.25), ring(BX, BY, 1.05), [[BX - .75, BY - .6], [BX + .75, BY + .6]]);
console.log({ thrown, missed: holes.length, drawn: pricked.length });

// ==== 5. THE PLATES ==================================================================
const PENS = { peach: ['#e3b392', .35], taupe: ['#b39c86', .3], mustard: ['#e0a11b', .4], orange: ['#e2521c', .4], brown: ['#4a2618', .3] };
const PAPER = '#f6eedf'; let n = 0; const all = [];
for (const [c, [hex, w]] of Object.entries(PENS)) {
  const lines = orderPlot({ width: W * S, height: H * S, lines: ink[c].map(q => ({ layer: c, points: q.map(([x, y]) => ({ x: x * S, y: y * S })) })) }).lines;
  const svg = toSVG({ lines, width: W * S, height: H * S }, { strokeColor: hex, strokeWidth: w * S, physicalWidth: W + 'mm', physicalHeight: H + 'mm', includeBackground: false });
  writeFileSync(join(out, `artwork-layer-${++n}-${c}.svg`), svg); all.push(svg);
  console.log(c, lines.length, (ink[c].reduce((a, q) => a + len(q), 0) / 1000).toFixed(1) + ' m');
}
const body = t => t.slice(t.indexOf('>', t.indexOf('<svg')) + 1, t.lastIndexOf('</svg>')), head = all[0].slice(0, all[0].indexOf('>', all[0].indexOf('<svg')) + 1);
writeFileSync(join(out, 'artwork-composite.svg'), `${head}\n<rect width="${W * S}" height="${H * S}" fill="${PAPER}"/>${all.map(body).join('\n')}</svg>\n`);
```

## Wishes

- A `wallpaper` generator: a repeating motif filled with lines parallel to its own edges.
  Dropping every second line gives a faded version that still registers with the original.
- A "two states" stencil in the stack: the same layer in one set of pens inside a shape
  and another set outside it.
