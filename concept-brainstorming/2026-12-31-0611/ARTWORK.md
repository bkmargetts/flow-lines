# An Hour Apart

*Five gel inks on black paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> The river is a border, and the border is a time zone. On the left it has just
> turned midnight. On the right there is an hour to go.
>
> From up here none of it makes a sound.
>
> Somebody on the right couldn't wait.

New Year's Eve from a window seat behind the wing. The left bank is covered in
fireworks, all the way to the coast. The right bank is only street lights: same
river, same kind of towns, still last year. One lit bridge joins them.

Fireworks are usually drawn from below, huge. From eleven kilometres up they are
the size of dandelions, and that is what I was drawn to: the loudest minute of the
year made small and silent. The picture reads in two steps. First the split
between the banks, then the single pink burst on the wrong side of it.

**The cull.** The first version had the wing lying across the river, which hid
both the border and the bridge. Its cities were single grids and looked like woven
cloth, so each town is now several districts with their own street directions.
The reflections went through staircase and Wi-Fi-symbol phases. Four seeds were
compared. 2027 won on the shape of its cities, and it is also the right number.

## Materials

| | Colour | Suggested | Width |
|---|---|---|---|
| Paper | near-black, faintly blue `#10131c` | smooth black card, 250–300 gsm, 297 × 420 mm | |
| Pen 1, slate | blue-grey `#66758c` | opaque pastel or grey gel | 0.3 mm |
| Pen 2, amber | street-light amber `#f0a63a` | opaque golden-yellow gel | 0.4 mm |
| Pen 3, white | warm white `#fbf7ea` | opaque white gel, Gelly Roll 05 or similar | 0.4 mm |
| Pen 4, rose | hot pink `#ff5f86` | opaque or fluorescent pink gel | 0.4 mm |
| Pen 5, mint | sea green `#62d9c4` | opaque pastel green gel | 0.4 mm |

Every ink must be opaque on black; ordinary fineliners will vanish. The slate has
to stay clearly dimmer than the rest. If the only grey to hand is a bright silver,
use the thinnest one you have.

## Process

1. Tape the sheet down on all four edges and leave it there for all five pens. There
   are no registration marks: the layers line up because the paper and the page origin
   do not move.
2. On an offcut of the same card, test that each pen makes a clean dot from a 0.2 mm
   stroke. Slow the pen-down if dots skip.
3. Plot `artwork-layer-1-slate.svg`: window, wing, horizon, water, frost and the
   bridge deck. Dry for 15 minutes.
4. Plot `artwork-layer-2-amber.svg`: the street lights. This is the long one, 12,495
   dots. Wipe the nib if the dots start to swell. Dry for 15 minutes.
5. Plot `artwork-layer-3-white.svg`: white fireworks, bridge lamps and stars. Dry for
   15 minutes.
6. Plot `artwork-layer-4-rose.svg`, dry for 15 minutes, then
   `artwork-layer-5-mint.svg`. Rose includes the early firework and the red
   light on the wingtip.
7. Leave overnight before lifting the tape. Gel on black card smears long after it
   looks dry.

**Presentation.** Thin black frame, float mounted or edge to edge, with no window
mat: the drawing already has a window. Hang it at seated eye level if you can. Write
the title in pencil on the back.

## Plot settings

- A3 portrait, 297 × 420 mm, plotted at 100 %. The drawing sits at least 18 mm inside
  every edge.
- Pen-down travel: slate 13.0 m in 421 strokes, amber 2.5 m in 12,495, white 1.6 m in
  2,193, rose 1.4 m in 1,218, mint 0.7 m in 737.
- The strokes are already ordered to cut pen-up travel. Do not merge or join paths in
  the plotter software: it would turn the lights into lines.
- `artwork-composite.svg` is all five layers on a paper-coloured background, for viewing
  only. Do not plot it.
- It has not been test-plotted.

## A note on the view

The ground is a true perspective from 11 km up, on a flat earth. The wing sweeps the
right way for a left-hand seat, and a left wingtip carries a red light, plotted here in
the pink pen. Each town's streets shrink with distance, while the lamps are spaced by
eye on the page so that they never fuse.

The fireworks are drawn several times too big; at true scale the near ones would be a
few millimetres across and the far ones barely a speck. The river is invented. Real ones like it
exist: the Guadiana, between Spain and Portugal, has an hour's difference between its
banks.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script below as
`make.mjs` anywhere and run:

```sh
node make.mjs . out          # seed 2027
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1800
```

Two runs gave byte-identical SVGs. No repo code is changed. The composition is drawn in
the script. The core package supplies the country roads (`simulateFracture`, the
crack-network generator), the noise, the stroke ordering and the SVG export.

```js
// node make.mjs <repoRoot> <outDir> [seed]
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { simulateFracture, orderPlot, toSVG, createNoise } = await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

const W = 297, H = 420, S = 10, SEED = +(process.argv[4] ?? 2027);      // S: svg units per mm
let s = SEED; const R = () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296;
for (let i = 0; i < 9; i++) R();
const rr = (a, b) => a + (b - a) * R();
const { hypot, cos, sin, atan2, PI, min, max, abs, floor, ceil, exp, log, sqrt, sign } = Math;
const clamp = (v, a = 0, b = 1) => max(a, min(b, v)), mix = (a, b, t) => a + (b - a) * t;
const noise = createNoise({ seed: SEED }), nz = (x, y) => noise.noise2D(x, y);
const ink = { slate: [], amber: [], white: [], rose: [], mint: [] };

// ---- the window: a superellipse ----------------------------------------------
const CX = 148.5, CY = 208, WA = 113, WB = 171, N = 3.3;
const win = (x, y, g = 0) => (abs(x - CX) / (WA + g)) ** N + (abs(y - CY) / (WB + g)) ** N;
const ring = (g, a0 = 0, a1 = 2 * PI, k = 500) => Array.from({ length: k + 1 }, (_, i) => {
  const a = mix(a0, a1, i / k), c = cos(a), n = sin(a);
  return [CX + (WA + g) * sign(c) * abs(c) ** (2 / N), CY + (WB + g) * sign(n) * abs(n) ** (2 / N)];
});

// ---- the wing: port side, seen from a seat behind it ---------------------------
const TE = [[250, 432], [220, 368], [186, 301]], LE = [[318, 350], [255, 319], [193, 292]];
const at = (P, t) => { const k = t < 0.5 ? 0 : 1, u = t * 2 - k; return [mix(P[k][0], P[k + 1][0], u), mix(P[k][1], P[k + 1][1], u)]; };
const WING = [...TE, [184.5, 284], [189.5, 282.5], ...[...LE].reverse()];
const inPoly = (P, x, y) => { let c = false; for (let i = 0, j = P.length - 1; i < P.length; j = i++) if ((P[i][1] > y) !== (P[j][1] > y) && x < (P[j][0] - P[i][0]) * (y - P[i][1]) / (P[j][1] - P[i][1]) + P[i][0]) c = !c; return c; };
const inWing = (x, y) => inPoly(WING, x, y);

const HOLE = [148.5, 366], outside = (x, y) => win(x, y) < 0.985 && !inWing(x, y) && hypot(x - HOLE[0], y - HOLE[1]) > 3.2;
const add = (c, pts, keep = outside) => {
  // resample finely so the clip is clean, then keep what survives
  let cur = []; const end = () => { if (cur.length > 1) ink[c].push({ layer: c, points: cur.map(([x, y]) => ({ x: x * S, y: y * S })) }); cur = []; };
  for (let i = 0; i < pts.length; i++) {
    if (i) { const [a, b] = [pts[i - 1], pts[i]], n = max(1, ceil(hypot(b[0] - a[0], b[1] - a[1]) / 0.5)); for (let k = 1; k < n; k++) { const p = [mix(a[0], b[0], k / n), mix(a[1], b[1], k / n)]; keep(...p) ? cur.push(p) : end(); } }
    keep(...pts[i]) ? cur.push(pts[i]) : end();
  }
  end();
};

// ---- the ground: pinhole camera, 11 km up; ground x (km across), z (km away) --------
const F = 250, ALT = 11, YH = 92;
const proj = (x, z) => [CX + F * x / z, YH + F * ALT / z];
const back = (px, py) => { const z = F * ALT / (py - YH); return [(px - CX) * z / F, z]; };
// the river is the border. Evenly spaced bends on the ground are log-spaced on the page
const riverX = d => { const u = log(max(d, 4) / 300); return 139 + 50 * (max(d, 4) / 300) ** 0.55 * sin(u * 2.9 + 3.0) + 5 * (d / 300) * nz(u * 4, 3); };
const riverW = d => 1.2 + 15.5 * (d / 300) ** 0.85 * (1 + 0.22 * nz(log(max(d, 4)) * 3, 8)) + 9 * exp(-(((d - COAST) / 5) ** 2));
const COAST = 13;
const coastY = px => COAST + 1.7 * nz(px / 34, 5) + 0.7 * nz(px / 9, 6) - 2.2 * clamp((px - 150) / 100) + 2.5 * clamp((120 - px) / 90);
const side = (px, py) => {               // -1 this year (left), 1 last year (right), 0 water
  const d = py - YH; if (d < coastY(px)) return 0;
  const q = px - riverX(d); return abs(q) < riverW(d) ? 0 : sign(q);
};

// ---- towns ------------------------------------------------------------------------
const towns = [];
const town = (px, py, r, dens = 1) => { const [x, z] = back(px, py); towns.push({ x, z, r, dens, a: rr(0, PI), px, py }); };
town(74, 262, 4.3, 1); town(216, 222, 5.2, 1);                      // the twin towns
town(78, 158, 8, 0.9); town(226, 158, 7, 0.85); town(84, 352, 2.3, 0.9); town(178, 345, 1.5, .85); town(136, 300, 1.3, .8); town(178, 268, 1.7, .85);
town(120, 126, 11, .9); town(200, 122, 13, .9); town(62, 119, 15, .9); town(150, 109, 26, .9); town(240, 116, 16, .9);
for (let i = 0; i < 400 && towns.length < 52; i++) {
  const d = 14 * (300 / 14) ** R(), px = rr(30, 266), py = YH + d; if (!side(px, py) || win(px, py) > 1.05) continue;
  const [x, z] = back(px, py), r = rr(0.5, 1.7) * (1 + z / 90);
  if (towns.some(t => hypot(t.x - x, t.z - z) < (t.r + r) * 1.25)) continue;
  towns.push({ x, z, r, dens: rr(.6, 1), a: rr(0, PI), px, py });
}
const lit = [];                                                    // every light, on a hash so none fuse
const hash = new Map(), key = (x, y) => floor(x) + ',' + floor(y);
const free = (x, y, g) => { for (let i = -1; i < 2; i++) for (let j = -1; j < 2; j++) for (const p of hash.get(floor(x) + i + ',' + (floor(y) + j)) ?? []) if (hypot(p[0] - x, p[1] - y) < g) return false; return true; };
const lamp = (x, y, g, c = 'amber') => { if (win(x, y) > .985 || !free(x, y, g)) return; const k = key(x, y); hash.has(k) || hash.set(k, []); hash.get(k).push([x, y]); lit.push([x, y, c]); };
const walk = (pts, gap, g, c, ok = (x, y) => side(x, y)) => {       // lamps at an even gap on the page
  let acc = 0, last = null;
  for (const [x, z] of pts) { if (z < 6) { last = null; continue; } const p = proj(x, z); if (last) { acc += hypot(p[0] - last[0], p[1] - last[1]); if (acc >= gap) { acc = 0; if (ok(...p, x, z)) lamp(...p, g, typeof c === 'function' ? c() : c); } } last = p; }
};
// the embankments, then the roads, then the streets
for (const q of [-1, 1]) for (let d = 300, a = 0; d > 15; d -= .1) { a += .1 * (1 + 12 / d); if (a > 1.25) { a = 0; const x = riverX(d) + q * (riverW(d) + .9 + d / 260); if (nz(d / 22, 40 + q) > -.45) lamp(x, YH + d, .8); } }
for (let px = 30; px < 268; px += .85) { const y = YH + coastY(px) + .7; if (side(px, y) && nz(px / 13, 70) > -.35) lamp(px, y, .7); }
// country roads: a crack network, laid on a log-depth sheet so blocks shrink with distance
const { cracks } = simulateFracture({ x0: 0, y0: 0, x1: 900, y1: 900, generations: 3, crackDensity: .55, stressScale: .4, straightness: .6, jitter: .25, anisotropy: 0, anisotropyAngle: 0, arrestThreshold: .1, captureRadius: 14, edgeNucleation: .4, step: 3 }, R, noise, createNoise({ seed: SEED + 1 }));
for (const c of cracks) if (c.generation < 2) {
  const pts = []; for (let i = 1; i < c.points.length; i++) { const [a, b] = [c.points[i - 1], c.points[i]], n = 14; for (let k = 0; k < n; k++) { const u = mix(a.x, b.x, k / n) / 900, v = mix(a.y, b.y, k / n) / 900, d = 13 * (330 / 13) ** v, z = F * ALT / d; pts.push([(mix(20, 277, u) - CX) * z / F, z]); } }
  walk(pts, c.generation ? 2.6 : 1.9, .95, 'amber');
}
for (const t of towns) {
  const near = t.z, ext = t.r * 1.35, K = 2 + floor(t.r * 250 / near / 9);
  // a town is a few districts, each with its own street direction and block size
  const dist = Array.from({ length: min(K, 9) }, (_, i) => { const a = rr(0, 2 * PI), q = i ? t.r * rr(.3, .95) : 0; return { x: t.x + q * cos(a), z: t.z + q * sin(a), a: t.a + rr(-.6, .6), blk: max(.12, near * rr(1.15, 2.1) / F) }; });
  const home = (x, z) => { let b = 0, m = 1e9; dist.forEach((d, i) => { const q = hypot(d.x - x, d.z - z); if (q < m) { m = q; b = i; } }); return b; };
  const dens = (x, z) => { const q = hypot(x - t.x, z - t.z) / t.r; return t.dens * (1 - q ** 1.3) + .75 * nz(x / t.r * 1.9 + t.a * 9, z / t.r * 1.9); };
  dist.forEach((D, id) => { const ca = cos(D.a), sa = sin(D.a);
    for (const ax of [0, 1]) for (let i = -ceil(ext / D.blk); i <= ext / D.blk; i++) {
      const major = i % 5 === 0, thr = major ? .06 : .36; if (!major && R() < .2) continue;
      const pts = [];
      for (let q = -ext; q <= ext; q += near / F * .12) {
        const o = i * D.blk + .16 * t.r * nz(q / t.r * .8 + 5 * ax, i * D.blk / t.r * .8 + D.a), [u, v] = ax ? [o, q] : [q, o];
        pts.push([D.x + u * ca - v * sa, D.z + u * sa + v * ca]);
      }
      // side streets come and go; main roads carry on
      walk(pts, major ? .92 : 1.25, major ? .6 : .82, () => R() < (major ? .12 : .04) ? 'white' : 'amber', (px, py, x, z) => side(px, py) && home(x, z) === id && dens(x, z) > thr + (major ? 0 : .22 * nz(x * 9 / t.r + i * 3, z * 9 / t.r)));
    } });
}

// ---- the bridge: the only thing that crosses ---------------------------------------
const bd = 163, bl = [riverX(bd) - riverW(bd) - 6, YH + bd + 5], br = [riverX(bd - 6) + riverW(bd) + 7, YH + bd - 9];
const bridge = [];
for (let i = 0; i <= 200; i++) bridge.push([mix(bl[0], br[0], i / 200), mix(bl[1], br[1], i / 200)]);
const nearBridge = (x, y) => { const t = clamp((x - bl[0]) / (br[0] - bl[0])); return x > bl[0] && x < br[0] && abs(y - mix(bl[1], br[1], t)) < 1.7; };

// ---- fireworks ----------------------------------------------------------------------
const shells = [], C = ['rose', 'white', 'mint', 'rose', 'white'];
const burst = (x, y, r, kind, c, c2) => {
  shells.push([x, y, r]);
  const ray = (a, r0, r1, g = 0, col = c) => { const p = [], w = rr(.93, 1.05); r1 *= w; a += rr(-.035, .035); for (let i = 0; i <= 8; i++) { const q = mix(r0, r1, i / 8); p.push([x + q * cos(a), y + q * sin(a) + g * (q / r) ** 2 * r]); } add(col, p); };
  const n = r < 1.6 ? 7 : r < 3 ? 11 : r < 5.5 ? 17 : 25, a0 = rr(0, 1);
  if (r < 1.6) { for (let i = 0; i < n; i++) ray(a0 + i / n * 2 * PI, r * .4, r); return; }
  if (kind === 0) for (let i = 0; i < n; i++) { const a = a0 + i / n * 2 * PI, k = rr(.9, 1.04); ray(a, r * .3, r * .62 * k); ray(a, r * .72 * k, r * k, .06, c2); }
  if (kind === 1) for (let i = 0; i < n; i++) { const a = a0 + i / n * 2 * PI + rr(-.06, .06); ray(a, r * .12, r * rr(.82, 1.05), .42); }
  if (kind === 2) { for (let i = 0; i < n * 1.3; i++) { const a = a0 + i / (n * 1.3) * 2 * PI; ray(a, r * .84, r); } for (let i = 0; i < n * .5; i++) ray(a0 + i / (n * .5) * 2 * PI, r * .12, r * .4, 0, c2); }
  if (kind === 3) for (let k = 1; k <= 4; k++) for (let i = 0, m = floor(n * (.35 + .2 * k)); i < m; i++) { const a = a0 + k * .4 + i / m * 2 * PI; ray(a, r * k / 4 - .2 - r * .035, r * k / 4, .08, k > 2 ? c : c2); }
};
const shoot = (px, py, r, kind = floor(rr(0, 4)), c = C[floor(R() * 5)]) => {
  if (shells.some(q => hypot(q[0] - px, q[1] - py) < (q[2] + r) * .93)) return;
  if (win(px, py, -r * .8) > 1 || inWing(px, py) || inWing(px + r, py + r)) return;
  let c2 = C[floor(R() * 5)]; if (R() < .4) c2 = c;
  burst(px, py, r, kind, c, c2);
  if (r > 3) { const L = r * rr(1.7, 2.3), b = rr(-1, 1); for (let q = r * 1.25; q < L; q += 1.5) add('slate', [[px + b * (q / L) ** 2, py + q], [px + b * ((q + .7) / L) ** 2, py + q + .7]]); }
};
const reach = d => .55 + 8.6 * (d / 300) ** .72;
shoot(66, 246, 10.5, 0, 'rose'); shoot(98, 322, 10, 1, 'white'); shoot(83, 201, 7.5, 2, 'mint');
for (let i = 0; i < 2600; i++) {
  const t = towns[floor(R() * towns.length)], a = rr(0, 2 * PI), q = t.r * sqrt(R()) * 1.15, z = t.z + q * sin(a); if (z < 7.5) continue;
  const [px, py] = proj(t.x + q * cos(a), z), d = py - YH; if (hypot(px - HOLE[0], py - HOLE[1]) < 22 || hypot(px - bl[0], py - bl[1]) < 17) continue; const r = reach(d) * rr(.42, 1.12);
  if (side(px, py) >= 0 || px + r > riverX(d) - riverW(d) - .5) continue;
  if (shells.length > 125) break; shoot(px, py - r * .5, r);
}
const leftShells = shells.length;
const EARLY = [214, 211]; shoot(...EARLY, 6.2, 1, 'rose');          // somebody couldn't wait

for (const [e, k] of [[bl, -1], [br, 1]]) for (let i = 1; i < 42; i++) { const x = e[0] + k * i * .95, y = e[1] - k * i * .36 + 2.2 * sin(i / 11); if (side(x, y) === k && !nearBridge(x, y)) lamp(x, y, .5, i % 3 ? 'amber' : 'white'); }

const FROST = [[-2.9, 5], [-2.35, 8.5], [-1.95, 4.2], [-1.45, 11.5], [-1.02, 6], [-.5, 9], [-.05, 4], [.55, 5.6], [1.3, 3.6], [1.95, 5], [2.65, 7]];
// ---- ink the lights, holding them clear of the bursts ----------------------------------
const clear = (x, y) => !shells.some(q => hypot(q[0] - x, q[1] - y) < q[2] * 1.12 + .3) && !nearBridge(x, y) && hypot(x - HOLE[0], y - HOLE[1]) > 10;
for (const [x, y, c] of lit) if (clear(x, y) && outside(x, y)) ink[c].push({ layer: c, points: [{ x: x * S - 1, y: y * S }, { x: x * S + 1, y: y * S }] });
for (const o of [-.55, .55]) add('slate', bridge.map(([x, y]) => [x, y + o]));
for (let i = 4; i < 200; i += 7) { const [x, y] = bridge[i]; add('white', [[x - .12, y], [x + .12, y]]); }
// colour on the water, along the left bank only
for (const [x, y, r] of shells.slice(0, leftShells)) {
  const d = y + r - YH, e = riverX(d) - riverW(d); if (r < 3.2 || e - x > 26) continue;
  const c = C[floor(R() * 3)], y0 = y + r * .3, k = rr(.35, .6);        // a loose column of broken light
  for (let i = 0; i < 7; i++) { const yy = y0 + (i + rr(-.25, .25)) * r * .26, dd = yy - YH, l = r * .27 * sin((i + .7) / 7.4 * PI) * rr(.35, 1.15), xx = riverX(y0 - YH) - riverW(y0 - YH) * k + r * rr(-.12, .12); if (!nearBridge(xx, yy) && !side(xx - l, yy) && !side(xx + l, yy)) add(c, [[xx - l, yy], [xx + l, yy]]); }
}
for (let d = 2.2; d < 300; d *= 1.06 + 1.2 / (d + 8)) for (let i = 0; i < (d < COAST ? 5 : 1); i++) {
  if (d > COAST && R() < .2) continue;
  const w = riverW(d), x = d < COAST ? rr(38, 262) : riverX(d) + rr(-.45, .45) * w, l = d < COAST ? rr(2, 9) : w * rr(.12, .42), y = YH + d;
  if (!nearBridge(x, y) && !inWing(x + l + 4, y) && (d < COAST || abs(x - riverX(d)) + l < w * .9) && !side(x - l, y) && !side(x + l, y)) add('slate', [[x - l, y], [x + l, y]]);
}
// a ship, waiting outside
add('white', [[176, 97.2], [176.3, 97.2]]); add('rose', [[177.5, 97.2], [177.7, 97.2]]);

// ---- horizon and stars --------------------------------------------------------------------
for (let k = 0; k < 3; k++) { const y = YH - k * (1.1 + k * .3); let x = 30; while (x < 268) { const l = k ? rr(6, 30) / k : 300, g = rr(4, 16) * k; add('slate', [[x, y], [x + l, y]]); x += l + g; } }
for (let i = 0; i < 46; i++) { const x = rr(38, 259), y = rr(40, 78); add('white', [[x - .1, y], [x + .1, y]]); }

// ---- the wing -------------------------------------------------------------------------------
const inW = (x, y) => win(x, y) < .985, wl = pts => add('slate', pts, inW);
const span = (f, a = 0, b = 1) => { const p = []; for (let i = 0; i <= 60; i++) { const t = mix(a, b, i / 60), u = at(TE, t), v = at(LE, t); p.push([mix(u[0], v[0], f), mix(u[1], v[1], f)]); } return p; };
wl(span(0)); wl(span(1)); wl(span(.985)); wl([TE[2], [184.5, 284], [189.5, 282.5], LE[2]]); wl([TE[2], LE[2]]);
wl(span(.26, .1, .93)); wl(span(.28, .1, .93)); wl(span(.82, .1, .96));
for (const t of [.3, .52, .7, .93]) { const u = at(TE, t), v = at(LE, t); wl([u, [mix(u[0], v[0], .28), mix(u[1], v[1], .28)]]); }
for (const t of [.24, .42, .6, .78]) { const u = at(LE, t), v = at(TE, t); wl([[mix(u[0], v[0], 0), mix(u[1], v[1], 0)], [mix(u[0], v[0], .18), mix(u[1], v[1], .18)]]); }
for (let i = 0; i < 15; i++) { const f = .84 + i * .0095; wl(span(f, .1, i % 2 ? .5 : mix(.84, .66, i / 15))); }
for (let i = 1; i < 12; i++) { const f = .28 + i * .035; wl(span(f, .1 + .02 * i, .92 - i * .055 - .04 * R())); }
for (let i = 0; i < 9; i++) wl(span(.03 + i * .026, .54, .69));
for (let i = 0; i < 6; i++) wl(span(.03 + i * .04, .72, .92));
for (let i = 0; i < 9; i++) wl(span(.03 + i * .026, .31, .51));
for (let k = 0; k < 4; k++) add('rose', Array.from({ length: 13 }, (_, i) => [193.6 + (.25 + k * .28) * cos(i * PI / 6), 291.2 + (.25 + k * .28) * sin(i * PI / 6)]), inW);

// ---- the cabin side of the glass ---------------------------------------------------------------
const all = () => true;
for (const g of [0, .5, 1, 5.2, 5.7, 17]) add('slate', ring(g), all);
for (let i = 0; i < 9; i++) add('slate', ring(6.6 + i * 1.05, PI * (1.0 + i * .034), PI * (2.0 - i * .034), 300), all);
for (let i = 0; i < 4; i++) add('slate', ring(1.8 + i * .8, PI * (.04 + i * .06), PI * (.96 - i * .06), 300), all);
for (const r of [.8, 1.15]) add('slate', Array.from({ length: 25 }, (_, i) => [HOLE[0] + r * cos(i * PI / 12), HOLE[1] + r * sin(i * PI / 12)]), all);

// ---- frost round the breather hole ----------------------------------------------------------------
for (const [a, L] of FROST) {
  const p = [], b = rr(-.3, .3); for (let q = 2.2; q <= L; q += .45) p.push([HOLE[0] + q * cos(a + b * q / 9), HOLE[1] + q * sin(a + b * q / 9)]);
  add('slate', p, inW);
  for (let k = 2; k < p.length - 1; k += 2) for (const e of [-1, 1]) { const l = (1 - k / p.length) * L * .085 * rr(.5, 1.3) + .25; add('slate', [p[k], [p[k][0] + l * cos(a + e), p[k][1] + l * sin(a + e)]], inW); }
}

// ---- export --------------------------------------------------------------------------------------
const COLORS = { slate: '#66758c', amber: '#f0a63a', white: '#fbf7ea', rose: '#ff5f86', mint: '#62d9c4' };
const PAPER = '#10131c', WID = { slate: 3, amber: 4.2, white: 4.2, rose: 4.2, mint: 4.2 };
const base = { backgroundColor: PAPER, physicalWidth: '297mm', physicalHeight: '420mm', precision: 1, optimizePaths: false };
let done = [];
Object.keys(ink).forEach((c, i) => {
  const r = orderPlot({ lines: ink[c], width: W * S, height: H * S, seed: SEED }); done.push(...r.lines);
  let m = 0; for (const l of r.lines) for (let k = 1; k < l.points.length; k++) m += hypot(l.points[k].x - l.points[k - 1].x, l.points[k].y - l.points[k - 1].y);
  console.log(c, r.lines.length, 'strokes', (m / S / 1000).toFixed(2), 'm');
  writeFileSync(join(out, `artwork-layer-${i + 1}-${c}.svg`), toSVG(r, { ...base, includeBackground: false, strokeColor: COLORS[c], strokeWidth: WID[c] }));
});
console.log('fireworks left', leftShells, 'right', shells.length - leftShells, 'towns', towns.length);
writeFileSync(join(out, 'artwork-composite.svg'), toSVG({ lines: done, width: W * S, height: H * S, seed: SEED }, { ...base, includeBackground: true, strokeWidth: 4.2, layerColors: COLORS, layerWidths: WID, preserveLayerOrder: true }));
```

## Wishes

- A **ground-plane camera** in core: lay any generator's lines on the ground and get
  them back in perspective, clipped at the horizon.
- A **dotted-line finish**: turn any line into evenly spaced dots with a minimum
  distance from every other dot, so crossings don't blob.
