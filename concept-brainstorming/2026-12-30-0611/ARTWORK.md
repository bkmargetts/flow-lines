# Off the Lead

*Three pens on white paper. A3 portrait, single sheet.*

![preview](preview.png)

## Artist statement

> Two of them went for the same walk. One went twenty-four metres. The other
> went about a hundred and thirty.
>
> The ball is still there.

Nobody is in the picture, but you can read the whole outing from the snow. They
come in at the bottom, side by side. A pause, and the lead comes off. The dog
goes round in a wide arc, finds that a squirrel has been through, and follows it
to a tree, which it circles twice. The squirrel is up there and not coming down.

Halfway up, the person stops and throws a ball. The dog runs straight to where
it landed and searches that spot very thoroughly. The ball bounced twice more
and is lying in the shade a little further on. The dog gives up, does some
large, pointless circles, and comes back to be clipped on. They leave as neatly
as they arrived.

**Why this one survived.** It makes sense from across a room: one steady line
and one ridiculous one. Up close there is a story to work out, in order, with
the only orange mark on the sheet as its last line. It also plays to what ink on
paper does well. The snow is just paper, and everything that isn't snow is a
hole in it or a shadow across it.

**What was thrown away.** Soft-edged shadows, truer to life, which looked like
feathers. Shadows with twice the twigs, which buried the tracks. A patch where
the dog rolled on its back, which came out looking like a ribcage. Boot prints
with a separate heel, which read as a row of exclamation marks. Ringed bounce
marks, which looked like three more balls.

## Materials

| | Colour | Suggested product | Line |
|---|---|---|---|
| Paper | clean cool white `#f5f6f4` | smooth hot-press, 300 gsm, 297 × 420 mm | |
| Pen 1, shadows | soft mid blue `#5f8bcb` | waterproof pigment fineliner; choose a sky or cornflower blue, not a royal blue | 0.3 mm |
| Pen 2, tracks | blue-black `#1b2747` | Sakura Pigma Micron 01, Blue-Black, or similar | 0.25 mm |
| Pen 3, the ball | bright orange `#f0621f` | opaque gel or fine acrylic marker | 0.4 mm |

Avoid cream paper: it turns the snow to sand. If the only blue to hand is a
strong one, test it beside the blue-black first. The shadows must stay clearly
paler than the prints.

## Process

1. Tape the sheet down on all four edges and leave it there for all three pens.
   There are no registration marks: the layers line up because the paper and the
   page origin do not move.
2. Plot `artwork-layer-1-blue.svg` with pen 1. The gaps in the shadows are
   intended: they are left for the prints.
3. Let the blue dry for ten minutes.
4. Plot `artwork-layer-2-navy.svg` with pen 2: every print, the tree trunk, the
   bounce marks and the outline of the ball. Check the first boot print at the
   bottom of the sheet sits cleanly in white before walking away.
5. Let it dry for ten minutes, then plot `artwork-layer-3-orange.svg` with pen 3.
   It is a disc about 4 mm across. If the pen leaves streaks, fill it by hand
   with one touch of the same ink.
6. Leave it for an hour before lifting the tape.

**Presentation.** Float mount on white in a thin pale-wood or white frame, with
no window mat. Keep the wide margin. Don't put the title on the front; write it
in pencil on the back.

## Plot settings

- A3 portrait, 297 × 420 mm, plotted at 100 %, drawing kept inside a 16 mm margin.
- Pen-down travel: blue 24.0 m in 5,174 strokes, navy 10.3 m in 4,168 strokes,
  orange under 0.1 m in 13 strokes.
- The prints are small: a paw is about 3 mm across. Use a fresh pen 2 and a slow
  speed for layer 2.
- `artwork-composite.svg` is all three layers on a paper-coloured background, for
  viewing only. Do not plot it.
- It has not been test-plotted.

## A note on the tracks

The scale is 17 mm to the metre, and both distances in the statement were
measured along the drawn paths at that scale. There are 35 boot prints and 315
paw prints on the sheet.

The dog's prints change with its pace. At a walk or trot they alternate left and
right. At a run they fall in groups of four with a gap between. The squirrel's
are sets of four with the big hind feet landing in front of the small front ones,
which is how you can tell it was heading for the tree. The shadows are three
bare trees grown in three dimensions and projected onto the ground from a sun 25°
up. Small rises in the snow bend them slightly.

Some things are cheated. The boots and paws are between one and a half and two
times life size, and the ball about four times. The tree is drawn as a bare
trunk, without the branches you would really see from above. The branch shadows
are sharper than they would be.

## Reproduction

From the repository root, after `pnpm install && pnpm build`, save the script below
as `make.mjs` anywhere and run:

```sh
node make.mjs . out          # seed 30
node scripts/svg-to-png.mjs out/artwork-composite.svg out/preview.png --width 1800
```

No repo code is changed. The composition is drawn in the script; the core package
supplies the noise, the stroke ordering and the SVG export.

```js
// node make.mjs <repoRoot> <outDir> [seed]
import { writeFileSync, mkdirSync } from 'node:fs';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const [root, out] = [resolve(process.argv[2] ?? '.'), resolve(process.argv[3] ?? 'out')];
const { orderPlot, toSVG, createNoise } = await import(pathToFileURL(join(root, 'packages/core/dist/index.js')).href);
mkdirSync(out, { recursive: true });

// ---- sheet in mm ------------------------------------------------------------
const W = 297, H = 420, S = 10, M = 16, SEED = +(process.argv[4] ?? 30);   // S: svg units per mm
const K = 17;                                   // mm per metre
let s = SEED;
const R = () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296;
const rr = (a, b) => a + (b - a) * R();
const { hypot, cos, sin, atan2, PI, min, max, abs, floor, ceil } = Math;
const clamp = (v, a = 0, b = 1) => max(a, min(b, v));
const noise = createNoise({ seed: SEED });
const nz = (x, y) => noise.noise2D(x, y);
const ink = { blue: [], navy: [], orange: [] };
const inside = ([x, y]) => x > M && x < W - M && y > M && y < H - M;
const push = (c, pts) => {                      // clip to the picture, then keep
  let cur = []; const end = () => { if (cur.length > 1) ink[c].push({ layer: c, points: cur.map(([x, y]) => ({ x: x * S, y: y * S })) }); cur = []; };
  for (const p of pts) inside(p) ? cur.push(p) : end(); end();
};

// ---- the light --------------------------------------------------------------
const SUN = -0.36, COT = 2.15;                  // direction shadows fall (rad), and length per unit of height
const LX = cos(SUN), LY = sin(SUN);
const bump = (x, y) => 1.5 * nz(x / 70, y / 70) + 0.5 * nz(x / 22 + 9, y / 22);   // how far drifts push a shadow (mm)

// ---- shadow raster: how much of the sun each spot has lost -------------------
const Q = 5, GW = W * Q, GH = H * Q, dark = new Float32Array(GW * GH);
function limb(a, b) {                           // a, b: [x, y, z, radius] in metres
  const P = [a, b].map(([x, y, z, r]) => [(x + z * COT * LX) * K, (y + z * COT * LY) * K, r * K, z * COT * 0.0032 * K]);
  const [p, q] = P, dx = q[0] - p[0], dy = q[1] - p[1], L2 = dx * dx + dy * dy || 1e-9, reach = max(p[2] + p[3], q[2] + q[3]) + 3;
  for (let j = max(0, floor((min(p[1], q[1]) - reach) * Q)); j < min(GH, ceil((max(p[1], q[1]) + reach) * Q)); j++)
    for (let i = max(0, floor((min(p[0], q[0]) - reach) * Q)); i < min(GW, ceil((max(p[0], q[0]) + reach) * Q)); i++) {
      let x = i / Q, y = j / Q; const o = bump(x, y); x += o * LX * 0.4 - o * LY; y += o * LY * 0.4 + o * LX;
      const t = clamp(((x - p[0]) * dx + (y - p[1]) * dy) / L2), d = hypot(p[0] + t * dx - x, p[1] + t * dy - y);
      const r = p[2] + (q[2] - p[2]) * t, bl = p[3] + (q[3] - p[3]) * t;      // half width, half blur
      const v = min(1, r / max(bl, 0.01)) * clamp((r + bl - d) / max(2 * min(bl, r), 0.15));
      const k = j * GW + i; if (v > dark[k]) dark[k] = v;
    }
}
const twigs = [];                               // the fine wood, one stroke each
function tree(tx, ty, h, seed, lean = 0) {      // base in mm, height in metres
  s = seed;
  const grow = (p, d, len, r, lv) => {
    const n = lv < 2 ? 7 : lv < 4 ? 5 : 3; let q = p, v = d; const line = [[...p, r]];
    for (let i = 0; i < n; i++) {
      v = v.map((c, k) => c + rr(-1, 1) * (lv ? 0.115 : 0.06) + (k === 2 && lv ? 0.1 : 0)); const l = hypot(...v); v = v.map((c) => c / l);
      const w = q.map((c, k) => c + (v[k] * len) / n), r1 = r * (1 - (0.6 * (i + 1)) / n);
      line.push([...w, r1]); q = w;
      if (lv < 4 && (lv ? i >= 1 : i >= 2)) for (let m = 0; m < (lv === 0 ? 2 : 1); m++) {
        if (lv && R() < 0.16) continue;
        const a = rr(0, 2 * PI), sp = rr(0.5, 0.95), u = abs(v[2]) < 0.9 ? [0, 0, 1] : [1, 0, 0];
        let e = [v[1] * u[2] - v[2] * u[1], v[2] * u[0] - v[0] * u[2], v[0] * u[1] - v[1] * u[0]]; const el = hypot(...e); e = e.map((c) => c / el);
        const f = [v[1] * e[2] - v[2] * e[1], v[2] * e[0] - v[0] * e[2], v[0] * e[1] - v[1] * e[0]];
        grow(q, v.map((c, k) => c * cos(sp) + (e[k] * cos(a) + f[k] * sin(a)) * sin(sp)), len * rr(0.42, 0.62) * (lv === 0 ? 1 - i * 0.06 : 1), r1 * rr(0.42, 0.62), lv + 1);
      }
    }
    // thick wood is hatched; anything finer than a pen or two is a single stroke
    let thin = []; for (let i = 0; i + 1 < line.length; i++) { if (line[i][3] * K > 0.42) limb(line[i], line[i + 1]); else thin.push(line[i]); }
    if (thin.length) { thin.push(line.at(-1)); twigs.push({ lv, pts: thin.map(([x, y, z]) => { const X = (x + z * COT * LX) * K, Y = (y + z * COT * LY) * K, o = bump(X, Y); return [X - o * LX * 0.4 + o * LY, Y - o * LY * 0.4 - o * LX]; }) }); }
  };
  grow([tx / K, ty / K, 0], [lean, 0, 1], h, h * 0.021, 0);
}
const T = [50, 212];
tree(T[0], T[1], 6.6, 5);
tree(-52, 408, 7.6, 11);
tree(-60, 118, 7, 23);

// ---- paths ------------------------------------------------------------------
const spline = (pts, step = 0.5) => {           // catmull-rom, resampled evenly; extra fields ride along
  const c = []; for (let i = 0; i + 1 < pts.length; i++) { const [a, b, d, e] = [pts[max(0, i - 1)], pts[i], pts[i + 1], pts[min(pts.length - 1, i + 2)]];
    for (let j = 0; j < 40; j++) { const t = j / 40; c.push([0, 1].map((q) => 0.5 * (2 * b[q] + (d[q] - a[q]) * t + (2 * a[q] - 5 * b[q] + 4 * d[q] - e[q]) * t * t + (3 * b[q] - a[q] - 3 * d[q] + e[q]) * t ** 3))); } }
  c.push(pts.at(-1).slice(0, 2));
  const o = [c[0]]; let acc = 0; for (let i = 1; i < c.length; i++) { let a = c[i - 1]; const b = c[i]; let l = hypot(b[0] - a[0], b[1] - a[1]);
    while (acc + l >= step) { const t = (step - acc) / l; a = [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t]; o.push(a); l = hypot(b[0] - a[0], b[1] - a[1]); acc = 0; } acc += l; }
  o.at = (d) => { const i = clamp(d / step, 0, o.length - 1.001), k = i | 0, f = i - k; return [o[k][0] + (o[k + 1][0] - o[k][0]) * f, o[k][1] + (o[k + 1][1] - o[k][1]) * f]; };
  o.dir = (d) => { const a = o.at(d - 2), b = o.at(d + 2); return atan2(b[1] - a[1], b[0] - a[0]); };
  o.len = (o.length - 1) * step; return o;
};
s = SEED;
const prints = [];                              // {x, y, a, kind, side}
const near = (x, y, g, f = () => true) => prints.some((p) => f(p) && hypot(p.x - x, p.y - y) < g + (p.kind === 'boot' ? 1.6 : 0));
const boot = (x, y, a, side) => prints.push({ x, y, a, kind: 'boot', side });
const stride = (path, from = 0) => { for (let d = from, k = 0; d < path.len; d += rr(11.6, 12.6), k++) { const [x, y] = path.at(d), a = path.dir(d), sd = k % 2 ? 1 : -1; boot(x - sin(a) * sd * 2.5, y + cos(a) * sd * 2.5, a + sd * 0.13 + rr(-0.05, 0.05), sd); } };
const A1 = [120, 338], A2 = [160, 236], A3 = [182, 76];
const own1 = spline([[106, 416], [110, 385], [118, 352]]), own2 = spline([[122, 326], [138, 290], [150, 262], [157, 249]]), own3 = spline([[166, 222], [168, 185], [158, 150], [164, 115], [178, 90]]), own4 = spline([[185, 62], [193, 38], [198, 4]]);
stride(own1, 2); boot(A1[0] - 3, A1[1] + 1, -1.5, -1); boot(A1[0] + 3.2, A1[1] - 0.5, -1.25, 1);
stride(own2); boot(A2[0] - 3.4, A2[1] - 2.6, -0.95, -1); boot(A2[0] + 2.6, A2[1] + 3.4, -0.5, 1);
stride(own3); boot(A3[0] - 3, A3[1] + 1, -1.35, -1); boot(A3[0] + 3, A3[1], -1.15, 1);
stride(own4);
const BALL = [262, 118], DENT = [226, 166];
const paw = (x, y, a, big = 1) => { if (![DENT, [242, 145], [253, 130]].some((q) => hypot(q[0] - x, q[1] - y) < 4.6) && !prints.some((p) => { const g = p.kind === 'boot' ? 1 : 0; if (!g) return hypot(p.x - x, p.y - y) < (p.kind === 'sq' ? 1.9 : 3.7); const c = cos(p.a), q = sin(p.a), u = (x - p.x) * c + (y - p.y) * q, v = -(x - p.x) * q + (y - p.y) * c; return (u / 6) ** 2 + (v / 3.4) ** 2 < 1; })) prints.push({ x, y, a, kind: 'paw', big }); };
let dogLen = 0;
const dog = (pts, gait) => {
  const p = spline(pts); dogLen += p.len;
  if (gait === 'gallop') for (let d = 0; d < p.len; ) {
    const lead = R() < 0.5 ? 1 : -1, st = rr(0.9, 1.1);
    [[0, 1.5], [4.4 * st, -1.3], [10.2 * st, 1.5], [14.4 * st, -1.1]].forEach(([u, v], i) => { const e = d + u; if (e > p.len) return; const [x, y] = p.at(e), a = p.dir(e); paw(x - sin(a) * v * lead, y + cos(a) * v * lead, a + rr(-0.12, 0.12), i > 1 ? 1 : 1.06); });
    d += 25.5 * st;
  } else { const g = gait === 'walk' ? 5.8 : 7.6, w = gait === 'walk' ? 1.7 : 1.1;
    for (let d = 1, k = 0; d < p.len; d += g * rr(0.93, 1.07), k++) { const [x, y] = p.at(d), a = p.dir(d), v = k % 2 ? w : -w; paw(x - sin(a) * v, y + cos(a) * v, a + rr(-0.12, 0.12)); } }
};
const sit = (x, y, a) => { for (const [u, v] of [[4, 1.6], [4.2, -1.6], [-2.5, 3], [-2.7, -3]]) paw(x + cos(a) * u - sin(a) * v, y + sin(a) * u + cos(a) * v, a); };

// the squirrel came first: bounds in sets of four, straight to the tree
const sq = spline([[284, 318], [250, 296], [205, 285], [160, 262], [105, 236], [T[0] + 7, T[1] + 3]]);
for (let d = 6; d < sq.len - 2; d += rr(10.5, 13)) { const [x, y] = sq.at(d), a = sq.dir(d); for (const [u, v, b] of [[2, 1.7, 1], [2.2, -1.7, 1], [-0.8, 0.75, 0], [-1.1, -0.75, 0]]) { const X = x + cos(a) * u - sin(a) * v, Y = y + sin(a) * u + cos(a) * v; if (!near(X, Y, 2.4, (p) => p.kind !== 'sq')) prints.push({ x: X, y: Y, a: a + v * 0.12, kind: 'sq', big: b }); } }

dog([[120, 416], [124, 385], [133, 352]], 'walk'); sit(133, 340, -1.9);
dog([[142, 332], [180, 338], [222, 358], [258, 352], [270, 326], [255, 306], [232, 300]], 'gallop');
dog([[224, 297], [203, 291], [163, 270], [106, 243], [72, 230]], 'trot');
dog([[68, 226], [66, 204], [48, 192], [30, 206], [36, 230], [58, 232], [72, 212], [58, 186], [34, 186], [22, 208], [30, 238], [52, 250]], 'trot');
dog([[58, 256], [80, 282], [92, 316], [80, 350], [50, 356], [36, 332], [50, 304], [88, 288], [128, 268], [150, 244]], 'gallop');
sit(172, 240, -2.6);
dog([[176, 226], [198, 198], [219, 174]], 'gallop');
dog([[224, 171], [232, 162], [225, 156], [216, 163], [220, 176], [234, 175], [240, 160], [229, 147], [212, 150], [205, 168], [214, 186], [236, 188]], 'walk');
dog([[238, 189], [214, 200], [186, 186], [150, 172], [118, 160]], 'trot');
dog([[112, 157], [82, 148], [50, 130], [38, 100], [58, 76], [92, 82], [104, 110], [84, 134], [52, 128], [34, 96], [52, 62], [96, 60], [122, 88], [116, 120], [90, 142]], 'gallop');
dog([[96, 138], [134, 128], [146, 98], [128, 66], [142, 44], [166, 52], [190, 72]], 'trot');
sit(196, 78, -2.2);
dog([[199, 62], [207, 38], [212, 4]], 'walk');

// ---- draw the prints ---------------------------------------------------------
const put = (p, pts, k = 1) => pts.map(([u, v]) => [p.x + (cos(p.a) * u - sin(p.a) * v) * k, p.y + (sin(p.a) * u + cos(p.a) * v) * k]);
const oval = (cx, cy, a, b, n = 14, rot = 0) => Array.from({ length: n + 1 }, (_, i) => { const t = (2 * PI * i) / n, x = a * cos(t), y = b * sin(t); return [cx + x * cos(rot) - y * sin(rot), cy + x * sin(rot) + y * cos(rot)]; });
const HEEL = [-4.0, -1.75], SOLE = [-0.75, 4.2];
const soleW = (u) => {                          // half width of a boot, heel at -4, toe at 4.2
  const w = u < -2.6 ? 1.22 : u < -0.6 ? 1.22 - 0.2 * sin((PI * (u + 2.6)) / 4) : 1.02 + (1.52 - 1.02) * Math.sin((PI / 2) * clamp((u + 0.6) / 2.5)) ** 1.5;
  return w * clamp(u < -2.6 ? 1 - ((-2.6 - u) / 1.42) ** 2.6 : u > 1.9 ? 1 - ((u - 1.9) / 2.32) ** 2.5 : 1) ** 0.5;
};
for (const p of prints) {
  const e = p.kind === 'boot' ? 0 : 2.2; if (p.x < M + e || p.x > W - M - e || p.y < M + e || p.y > H - M - e) { p.gone = true; continue; }
  if (p.kind === 'boot') {
    const mid = (u) => 0.16 * -p.side * clamp((u + 1) / 3);           // the sole curves inwards
    const us = Array.from({ length: 49 }, (_, i) => 0.1 - 4.11 * cos((PI * i) / 48)), edge = (sg, g) => us.map((u) => [u * (1 - g * 0.05), mid(u) + sg * max(0, soleW(u) - g)]);
    push('navy', put(p, [...edge(1, 0), ...edge(-1, 0).reverse()]));
    for (const [a, b] of [HEEL, SOLE]) for (let u = a + 0.45; u < b - 0.3; u += 0.5) { const w = soleW(u) - 0.3; if (w > 0.15) push('navy', put(p, [[u, mid(u) - w], [u + 0.25, mid(u)], [u, mid(u) + w]])); }
    // the wall nearest the sun is in its own shade: go over it again
    const sg = Math.sign(sin(p.a) * LX - cos(p.a) * LY) || 1;
    for (const g of [0.1, 0.24, 0.42]) push('navy', put(p, edge(sg, g).slice(4, -4)));
  } else if (p.kind === 'paw') {
    const k = p.big * 1.14;
    for (const f of [1, 0.62, 0.25]) push('navy', put(p, [[0.16, 0], [0.08, 0.32], [-0.2, 0.56], [-0.5, 0.82], [-0.86, 0.78], [-0.98, 0.42], [-0.84, 0], [-0.98, -0.42], [-0.86, -0.78], [-0.5, -0.82], [-0.2, -0.56], [0.08, -0.32], [0.16, 0]].map(([u, v]) => [(u + 0.45) * f - 0.45, v * f]), k));
    for (const [u, v, q] of [[0.42, 0.98, 0.35], [1.12, 0.42, 0.1], [1.12, -0.42, -0.1], [0.42, -0.98, -0.35]]) for (const f of [1, 0.4]) push('navy', put(p, oval(u, v, 0.42 * f, 0.26 * f, 8, q), k));
  } else for (const f of p.big ? [1, 0.35] : [1]) push('navy', put(p, p.big ? oval(0, 0, 1.05 * f, 0.4 * f, 10) : oval(0, 0, 0.3, 0.26, 7)));
}

// ---- the ball: one hole, one skip, and where it got to -------------------------
const hollow = (x, y, r) => {                   // only the shaded wall is drawn; the paper is the rest of the hole
  for (let i = 0; i * 0.4 < r * 0.95; i++) { const e = i * 0.4, h = 1.75 * (1 - (e / r) ** 1.5) + 0.12;
    push('navy', Array.from({ length: 19 }, (_, k) => { const a = SUN + PI - h + (h * k) / 9; return [x + r * cos(a) + e * LX, y + r * 0.94 * sin(a) + e * LY]; })); } };
hollow(...DENT, 2.3); hollow(242, 145, 1.9); hollow(253, 130, 1.5);
push('navy', oval(...BALL, 2.15, 2.15, 36)); 
for (let y = -1.7; y <= 1.7; y += 0.3) { const w = Math.sqrt(1.88 ** 2 - y * y); push('orange', [[BALL[0] - w, BALL[1] + y], [BALL[0] + w, BALL[1] + y]]); }
push('orange', oval(...BALL, 1.85, 1.85, 36));

// ---- hatch the shadows, holding off every print ---------------------------------
const holds = (x, y) => {
  if (hypot(x - BALL[0], y - BALL[1]) < 3.4 || hypot(x - DENT[0], y - DENT[1]) < 2.8 || hypot(x - 242, y - 145) < 2.4 || hypot(x - 253, y - 130) < 2 || hypot(x - T[0], y - T[1]) < 2.6) return true;
  for (const p of bucket[(y / 10 | 0) * 40 + (x / 10 | 0)] ?? []) { const c = cos(p.a), q = sin(p.a), u = (x - p.x) * c + (y - p.y) * q, v = -(x - p.x) * q + (y - p.y) * c;
    if (p.kind === 'boot' ? (abs(u) < 4.7 && abs(v) < max(1.0, soleW(clamp(u, -3.8, 4)) + 0.5)) : p.kind === 'paw' ? ((u - 0.2) / 2.0) ** 2 + (v / 1.75) ** 2 < 1 : u * u + v * v * 4 < 1.7) return true; }
  return false;
};
const bucket = {}; for (const p of prints) if (!p.gone) for (let j = -1; j < 2; j++) for (let i = -1; i < 2; i++) (bucket[(p.y / 10 + j | 0) * 40 + (p.x / 10 + i | 0)] ??= []).push(p);
const D = (x, y) => { const i = clamp(x * Q, 0, GW - 1) | 0, j = clamp(y * Q, 0, GH - 1) | 0; return dark[j * GW + i]; };
const HA = 1.02, PITCH = 0.44, THR = [0.12, 0.5, 0.3, 0.5];      // every fourth line reaches into the palest shade
{ const c = cos(HA), q = sin(HA); let n = 0;
  for (let o = -430; o < 430; o += PITCH, n++) { let cur = [], miss = 0; const end = () => { if (cur.length > 3) push('blue', cur); cur = []; };
    for (let t = -60; t < 560; t += 0.2) { const w = 0.35 * nz(t / 60, o / 25), x = o * q + t * c + w * -q + 40, y = -o * c + t * q + w * c;
      if (!inside([x, y])) { end(); continue; }
      D(x, y) > THR[n & 3] + 0.05 * nz(x / 3, y / 3) && !holds(x, y) ? cur.push([x, y]) : end(); } end(); } }
for (const g of twigs) { if (g.pts.length < 2) continue; const c = spline(g.pts, 0.25); let cur = []; const lift = 0.62 - g.lv * 0.11, z = rr(0, 99), end = () => { if (cur.length > 9) push('blue', cur); cur = []; };
  for (const p of c) inside(p) && !holds(...p) && D(...p) < 0.3 && nz(p[0] / 16 + z, p[1] / 16) > -0.6 - lift ? cur.push(p) : end(); end(); }

// ---- the tree itself, from above: a dark round of bark ---------------------------
for (let r = 2.5; r > 0.2; r -= 0.3) push('navy', oval(T[0], T[1], r, r * 0.96, 26));

// ---- write ------------------------------------------------------------------
const page = { width: W * S, height: H * S };
const INK = { blue: '#5f8bcb', navy: '#1b2747', orange: '#f0621f' }, PEN = { blue: 0.3, navy: 0.25, orange: 0.4 };
const svg = (res) => toSVG(res, { physicalWidth: `${W}mm`, physicalHeight: `${H}mm`, precision: 2, includeBackground: false, strokeWidth: 0.3 * S, layerColors: INK, layerWidths: Object.fromEntries(Object.entries(PEN).map(([k, v]) => [k, v * S])) });
const done = []; let i = 0;
for (const c of ['blue', 'navy', 'orange']) {
  const r = orderPlot({ lines: ink[c], ...page }); done.push(...r.lines); writeFileSync(join(out, `artwork-layer-${++i}-${c}.svg`), svg(r));
  const len = r.lines.reduce((a, l) => a + l.points.slice(1).reduce((b, q, j) => b + hypot(q.x - l.points[j].x, q.y - l.points[j].y), 0), 0) / S / 1000;
  console.log(c, r.lines.length, 'strokes', len.toFixed(1), 'm');
}
const own = own1.len + own2.len + own3.len + own4.len + 60;
console.log('boots', prints.filter((p) => p.kind === 'boot' && !p.gone).length, 'paws', prints.filter((p) => p.kind === 'paw' && !p.gone).length, 'owner m', (own / K).toFixed(0), 'dog m', (dogLen / K).toFixed(0), 'ratio', (dogLen / own).toFixed(2));
const comp = svg({ ...page, lines: done });
writeFileSync(join(out, 'artwork-composite.svg'), comp.replace(/(<svg[^>]*>)/, `$1<rect width="${W * S}" height="${H * S}" fill="#f5f6f4"/>`));
```

## Wishes

- **A tracks generator.** Footprints along a path, with gaits, would suit many
  scenes and could take any path as input.
- **Cast shadows for `botanical`.** Its plants are flat, so the trees here had to
  be grown separately to throw a believable shadow.
