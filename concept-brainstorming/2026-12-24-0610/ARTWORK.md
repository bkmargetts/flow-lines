# One of Them Is Out

*Three opaque gel inks on midnight-blue paper. Plotted on A3 portrait, trimmed to 277 × 400 mm.*

## Artist statement

The lights come out of the loft in the same knot every year, although nobody
ever puts them away knotted. You tip them onto the dark carpet, plug them in
before untangling anything, and look for the dead one.

This is that minute. One flex, a metre and a half long at the size it is
drawn, runs in from the bottom edge, coils, crosses itself, and stops. It
carries forty-two bulbs. Forty-one are lit.

There is no grey and no wash. The light is made only of short gold dashes,
engraver's marks laid along the contours of the combined brightness: packed
tight against a bulb, bending around its neighbours, thinning to stray flecks
where the room takes over. The dead bulb, near the top of the big loop, gives
off no dashes, so the glow has a bite taken out of it there. It is drawn in the
flex's green and nothing else, with its filament showing, because it is the
only bulb you can look straight into.

**Why it survived.** The first test renders were fat corrugated hoses, laces,
geodes, marbling, warped rules and gestural bars, and none of them was about
anything. The `tangles` generator drawn thin suddenly looked like something
from a cupboard. I then scouted sixty strands and drew eight in full. Seed 56
won because it wanders down the sheet as a line, not a ball: a lazy top loop,
one tight coil, two open rings, then the run to the socket. Three things were
fixed on the way: the light had a hard cookie-cutter rim, the flex was too dim
to follow, and there was no dead bulb. I tried ten candidates for that. Inside
the tangle its neighbours covered for it; on the outer edge of the loop you
notice.

From across a room it is a warm, lopsided glow. Close up it is a few thousand
separate marks, all of them flowing round something.

## Materials

| | |
|---|---|
| Paper | Midnight-blue / blue-black card, smooth, 270–300 gsm, A3 (`#14161f`). Plain black card also works; a visibly blue one is warmer. |
| Pen 1, light | Metallic or ochre gold gel, 0.4 mm line (`#c8923a`) |
| Pen 2, flex | Opaque mint/pine green gel, 0.4 mm line (`#5fc08f`) |
| Pen 3, bulbs | Opaque pale warm yellow gel, 0.5 mm line (`#ffe9a8`). If that is hard to find, use cream. Avoid pure white, which turns the bulbs cold. |
| Finishing | Sharp scalpel, steel rule, low-tack tape, black or dark-stained box frame |

Swatch all three on an offcut first. Gel inks sold as "opaque" vary a lot on
dark stock, and the order of brightness must be bulbs, then flex, then light.

## Process

1. Tape the A3 sheet down by its corners, portrait. It **does not move**
   until all three pens are done; that is the registration method.
2. Plot `artwork-layer-1-light.svg` with the **gold** pen. Leave it 15 minutes:
   metallic gel stays wet longer than it looks.
3. Plot `artwork-layer-2-flex.svg` with the **green** pen. This is the twisted
   cable, all the sockets, and the dead bulb. Leave it 10 minutes.
4. Plot `artwork-layer-3-bulb.svg` with the **pale yellow** pen, slowly (about
   half speed). Each bulb is seven nested outlines that close into solid,
   slightly raised ink. If any paper shows through, plot this file again
   without moving the sheet. Leave it for an hour before touching it.
5. Do not repair the dead bulb. It is not a plotting error.
6. Trim **10 mm off all four sides**, to 277 × 400 mm. The flex is plotted 3 mm
   past the bottom cut, so the trim makes it run clean off the edge of the
   sheet, on its way to the socket.
7. Float mount on black, 15 mm spacers, no window mat: the dark around the glow
   needs to run into the dark of the frame. Light it from the side so the
   raised bulbs catch.

`artwork.svg` is the three layers together on a paper-coloured ground, for
reference. Plot the layer files. `preview.png` shows the sheet after trimming.

## Plot settings

- A3 portrait (297 × 420 mm), SVG in true mm. Do not let the plotter software
  re-fit or centre the individual layers.
- Furthest ink from the origin: x 21–283 mm, y 27–413 mm. The machine needs to
  reach within **7 mm of the bottom edge**, for the flex tail only.

| Layer | Pen | Strokes | Drawn length |
|---|---|---|---|
| 1 light | 0.4 gold | 4,567 | 11.9 m |
| 2 flex | 0.4 green | 567 | 3.2 m |
| 3 bulb | 0.5 pale yellow | 287 | 4.7 m |

Layer 1 is almost all pen lifts, so a fast pen-up matters more than draw speed.

## Reproduction

After `pnpm install && pnpm build`, save the script below as `lights.mjs`
anywhere and run it **from the repo root**. Tangle seed `56`, turned `90`
degrees, dead bulb `33`, strand clearance `2` mm. Running it twice gave
byte-identical files.

```sh
node lights.mjs 56 artwork 90 33 2 --layers

# preview: the 10 mm trim, then rasterize
sed -e 's/width="297mm" height="420mm" viewBox="0 0 2970 4200"/width="277mm" height="400mm" viewBox="100 100 2770 4000"/' artwork.svg > trimmed.svg
node scripts/svg-to-png.mjs trimmed.svg preview.png --width 1800
```

The strand's path and its over/under order at every self-crossing come from
core's `tangles` generator. The script scales that up to the sheet, adds the
lead to the bottom edge, and draws the flex, bulbs and light over it.

```js
// usage (repo root): node lights.mjs <seed> <outPrefix> [rotationDeg] [deadIndex] [clearance]
import { pathToFileURL } from 'node:url';
import { resolve } from 'node:path';
import { writeFileSync } from 'node:fs';
const core = (p) => import(pathToFileURL(resolve('packages/core/dist', p)).href);
const { buildTangleScene } = await core('tangles/index.js');
const { orderPlot, toSVG, toSVGLayers, measurePenTravel, createNoise } = await core('index.js');

const SEED = +(process.argv[2] ?? 24), OUT = process.argv[3] ?? 'artwork';
const ROT = +(process.argv[4] ?? 0) * Math.PI / 180, DEAD = +(process.argv[5] ?? -1), CLEAR = +(process.argv[6] ?? 2);
const W = 297, H = 420, M = 14;                 // mm
const K = 4;                                    // generator px/mm
let rs = SEED * 7919 + 13;                      // repo-style LCG
const rand = () => ((rs = (rs * 1664525 + 1013904223) >>> 0) / 4294967296);
const noise = createNoise(SEED + 5);

// ---- 1. the tangle: one strand, both ends on the page ----
const sc = buildTangleScene({ width: W * K, height: H * K, margin: 34 * K, seed: SEED, count: 1,
  radiusMin: 1.05 * K, radiusMax: 1.05 * K, wander: 1, cuffChance: 1, clearance: CLEAR * K,
  wobble: 0.5, penWidth: 0.3 * K, gap: 0.5 * K, shadowHatch: 0, shading: 0 });
const st = sc.strands[0];
const rot = st.pts.map((p) => ({ x: p.x * Math.cos(ROT) - p.y * Math.sin(ROT), y: p.x * Math.sin(ROT) + p.y * Math.cos(ROT) }));
const bx = [Math.min(...rot.map((p) => p.x)), Math.max(...rot.map((p) => p.x))];
const by = [Math.min(...rot.map((p) => p.y)), Math.max(...rot.map((p) => p.y))];
const TOP = 52, BOT = 88, SIDE = 46;
const F = Math.min((W - 2 * SIDE) / (bx[1] - bx[0]), (H - TOP - BOT) / (by[1] - by[0]));
const ox = W / 2 - F * (bx[0] + bx[1]) / 2, oy = TOP + (H - TOP - BOT - F * (by[1] - by[0])) / 2 - F * by[0];
let body = rot.map((p) => ({ x: ox + F * p.x, y: oy + F * p.y }));
let arcs0 = st.arc.map((a) => a * F);
let cross = sc.crossings.map((c, i) => ({ a: c.a.arc * F, b: c.b.arc * F, aTop: sc.aOnTop[i] }));
// the flex runs off the sheet from whichever end is lower
const L0 = arcs0.at(-1);
if (body[0].y < body.at(-1).y) {
  body.reverse(); arcs0 = arcs0.map((a) => L0 - a).reverse();
  cross = cross.map((c) => ({ a: L0 - c.a, b: L0 - c.b, aTop: c.aTop }));
}
// ---- lead: a slack cubic from the bottom edge into that end ----
const s0 = body[0], s1 = body[5], hl = Math.hypot(s1.x - s0.x, s1.y - s0.y);
const back = { x: (s0.x - s1.x) / hl, y: (s0.y - s1.y) / hl };
const footX = s0.x + (s0.x > W / 2 ? -1 : 1) * 70;
const P = [{ x: footX, y: H - 7 }, { x: footX - 8, y: H - M - 60 }, { x: s0.x + back.x * 55, y: s0.y + back.y * 55 }, s0];
const lead = [];
for (let i = 0; i < 400; i++) { const t = i / 400, u = 1 - t;
  const f = (k) => u*u*u*P[0][k] + 3*u*u*t*P[1][k] + 3*u*t*t*P[2][k] + t*t*t*P[3][k]; lead.push({ x: f('x'), y: f('y') }); }
const raw = [...lead, ...body];
// uniform 0.25 mm resample
const cum = [0]; for (let i = 1; i < raw.length; i++) cum.push(cum[i-1] + Math.hypot(raw[i].x-raw[i-1].x, raw[i].y-raw[i-1].y));
const LEAD = cum[lead.length], LEN = cum.at(-1), DS = 0.25, N = Math.floor(LEN / DS);
const pts = []; { let j = 0; for (let i = 0; i <= N; i++) { const a = i * DS; while (j < cum.length - 2 && cum[j+1] < a) j++;
  const t = (a - cum[j]) / (cum[j+1] - cum[j] || 1); pts.push({ x: raw[j].x + t*(raw[j+1].x-raw[j].x), y: raw[j].y + t*(raw[j+1].y-raw[j].y) }); } }
const bodyScale = (LEN - LEAD) / L0;
const tan = (i) => { const a = pts[Math.max(0, i-4)], b = pts[Math.min(N, i+4)], l = Math.hypot(b.x-a.x, b.y-a.y) || 1; return { x: (b.x-a.x)/l, y: (b.y-a.y)/l }; };
const T = pts.map((_, i) => tan(i));

// ---- 2. crossings: generator's weave inside the body, lead always underneath ----
const A = 0.95, PITCH = 7.5, REACH = A + 1.0;   // flex half-width, twist pitch, reserved half-gap
const overs = cross.map((c) => ({ o: LEAD + (c.aTop ? c.a : c.b) * bodyScale, u: LEAD + (c.aTop ? c.b : c.a) * bodyScale }));
for (let i = 0; i < LEAD / DS; i += 2) for (let j = Math.ceil(LEAD / DS) + 40; j < N; j += 2)
  if (Math.hypot(pts[i].x-pts[j].x, pts[i].y-pts[j].y) < 0.4) overs.push({ o: j * DS, u: i * DS });
const hidden = new Uint8Array(N + 1);
for (const { o, u } of overs) { const oi = Math.round(o / DS), ui = Math.round(u / DS);
  for (let i = Math.max(0, ui - 48); i <= Math.min(N, ui + 48); i++) for (let j = Math.max(0, oi - 40); j <= Math.min(N, oi + 40); j++)
    if (Math.hypot(pts[i].x-pts[j].x, pts[i].y-pts[j].y) < REACH + 0.35) { hidden[i] = 1; break; } }

// ---- 3. bulbs ----
const bulbShape = (b, grow = 0) => { // closed candle-bulb outline, local x along axis
  const out = [], len = 9.4, w = 2.75; const n = 40;
  const prof = (t) => w * Math.pow(Math.sin(Math.PI * Math.pow(t, 0.62)), 0.85) * (1 - 0.18 * t) + 0.55 * (1 - t);
  for (let i = 0; i <= n; i++) { const t = i / n; out.push([t * len, prof(t)]); }
  const up = out.map(([x, y]) => [x, y]), dn = out.slice().reverse().map(([x, y]) => [x, -y]);
  const cx = len * 0.5; const s = grow;
  return [...up, ...dn, up[0]].map(([x, y]) => { const lx = cx + (x - cx) * (1 + s / 4.7), ly = y * (1 + s / 2.75);
    return { x: b.x + b.ax * (4.6 + lx) - b.ay * ly, y: b.y + b.ay * (4.6 + lx) + b.ax * ly }; });
};
const seg = (p, a, b) => { const dx = b.x-a.x, dy = b.y-a.y, t = Math.max(0, Math.min(1, ((p.x-a.x)*dx+(p.y-a.y)*dy)/(dx*dx+dy*dy))); return Math.hypot(p.x-a.x-t*dx, p.y-a.y-t*dy); };
const spine = (b) => [{ x: b.x + b.ax * 1.2, y: b.y + b.ay * 1.2 }, { x: b.x + b.ax * 12.6, y: b.y + b.ay * 12.6 }];
const bulbs = [];
const STEP = 37;
for (let a = 34; a < LEN - 3; a += STEP) {
  let best = null, bs = -1e9;
  for (let da = -9; da <= 9; da += 1.5) for (const side of [-1, 1]) for (const tilt of [-0.5, -0.25, 0, 0.25, 0.5]) {
    const i = Math.round((a + da) / DS); if (i < 0 || i > N) continue;
    const base = Math.atan2(T[i].x * side, -T[i].y * side) + tilt;
    const b = { x: pts[i].x, y: pts[i].y, ax: Math.cos(base), ay: Math.sin(base), i };
    const [s, e] = spine(b);
    let wire = 99; for (let j = 0; j <= N; j += 6) if (Math.abs(j - i) > 14 / DS) wire = Math.min(wire, seg(pts[j], s, e));
    for (let j = Math.max(0, i - 56); j <= Math.min(N, i + 56); j += 6) if (Math.abs(j - i) > 14) wire = Math.min(wire, seg(pts[j], { x: b.x + b.ax * 6, y: b.y + b.ay * 6 }, e));
    let other = 99; for (const q of bulbs) { const [s2, e2] = spine(q); for (let k = 0; k <= 6; k++) {
      const m = { x: s.x + (e.x-s.x)*k/6, y: s.y + (e.y-s.y)*k/6 }, m2 = { x: s2.x + (e2.x-s2.x)*k/6, y: s2.y + (e2.y-s2.y)*k/6 }; other = Math.min(other, seg(m, s2, e2), seg(m2, s, e)); } }
    const edge = Math.min(e.x, W - e.x, e.y, H - e.y) - M;
    const sco = Math.min(wire, 6) * 1.2 + Math.min(other, 9) * 2.2 - Math.abs(da) * 0.12 - Math.abs(tilt) * 1.2 + (hidden[i] ? -9 : 0) + (edge < 6 ? -30 : 0) + rand() * 1.5;
    if (sco > bs) { bs = sco; best = { ...b, other }; }
  }
  if (best && best.other > 6.2) bulbs.push(best);
}
const lit = bulbs.filter((_, i) => i !== DEAD);
const dead = bulbs[DEAD];
const flame = (b) => ({ x: b.x + b.ax * 9.2, y: b.y + b.ay * 9.2 });

// ---- 4. masks (0.25 mm raster): bulbs reserve paper from flex, both reserve it from light ----
const G = 4, gw = W * G, gh = H * G;
const mBulb = new Uint8Array(gw * gh), mAll = new Uint8Array(gw * gh);
const disc = (m, x, y, r) => { for (let j = Math.max(0, Math.floor((y-r)*G)); j <= Math.min(gh-1, (y+r)*G); j++) for (let i = Math.max(0, Math.floor((x-r)*G)); i <= Math.min(gw-1, (x+r)*G); i++) if (Math.hypot(i/G-x, j/G-y) <= r) m[j*gw+i] = 1; };
const at = (m, p) => { const i = Math.round(p.x*G), j = Math.round(p.y*G); return i < 0 || j < 0 || i >= gw || j >= gh ? 1 : m[j*gw+i]; };
for (const b of bulbs) for (let s = 1.8; s <= 13.6; s += 0.3) { const t = Math.max(0, (s - 4.6) / 9.4);
  const r = s < 4.6 ? 1.5 : 2.75 * Math.pow(Math.max(0, Math.sin(Math.PI * Math.pow(t, 0.62))), 0.85) * (1 - 0.18*t) + 0.3;
  disc(mBulb, b.x + b.ax*s, b.y + b.ay*s, r + 0.55); disc(mAll, b.x + b.ax*s, b.y + b.ay*s, r + 1.15); }
for (let i = 0; i <= N; i += 2) disc(mAll, pts[i].x, pts[i].y, A + 0.85);

const lines = [];
const add = (points, layer) => points.length > 1 && lines.push({ points, layer });
// ---- 5. flex: two conductors twisted round each other ----
for (const c of [0, 1]) { let run = [];
  for (let i = 0; i <= N; i++) { const s = i * DS, ph = Math.PI * 2 * s / PITCH + 0.35 * noise.noise2D(s / 40, 3) * 3;
    const off = A * Math.sin(ph + c * Math.PI), over = Math.cos(ph) > 0 ? 0 : 1;
    const p = { x: pts[i].x - T[i].y * off, y: pts[i].y + T[i].x * off };
    const under = over !== c && Math.abs(Math.sin(ph)) < 0.5;
    if (hidden[i] || under || at(mBulb, p)) { if (run.length > 4) add(run, 'flex'); run = []; } else run.push(p); }
  if (run.length > 4) add(run, 'flex'); }
// ---- 6. sockets + bulbs ----
const loc = (b, x, y) => ({ x: b.x + b.ax*x - b.ay*y, y: b.y + b.ay*x + b.ax*y });
for (const b of bulbs) {
  add([loc(b,1.5,-1.0), loc(b,4.3,-1.35), loc(b,4.3,1.35), loc(b,1.5,1.0), loc(b,1.5,-1.0)], 'flex');
  add([loc(b,2.4,-1.05), loc(b,2.4,1.05)], 'flex'); add([loc(b,3.35,-1.15), loc(b,3.35,1.15)], 'flex');
  if (b === dead) { add(bulbShape(b), 'flex');
    add([loc(b,4.7,-0.4), loc(b,8.2,-0.8), loc(b,8.9,-0.3), loc(b,8.4,0.1)], 'flex'); add([loc(b,4.7,0.4), loc(b,8.0,0.9), loc(b,9.0,0.6)], 'flex');
  } else for (let g = 0; g > -2.7; g -= 0.42) add(bulbShape(b, g), 'bulb');
}
// ---- 7. light: engraved dashes lying along the contours of the summed light ----
const R0 = 9.5;
const light = (x, y) => { let v = 0; for (const b of lit) { const f = b.f ??= flame(b); v += Math.exp(-Math.hypot(x-f.x, y-f.y) / R0); } return v; };
const cell = 9, grid = new Map(), key = (i, j) => i * 4096 + j;
const near = (x, y, d) => { const ci = Math.floor(x/cell), cj = Math.floor(y/cell); for (let i = ci-1; i <= ci+1; i++) for (let j = cj-1; j <= cj+1; j++) for (const q of grid.get(key(i,j)) ?? []) if (Math.hypot(q.x-x, q.y-y) < d) return true; return false; };
const put = (p) => { const k = key(Math.floor(p.x/cell), Math.floor(p.y/cell)); grid.has(k) ? grid.get(k).push(p) : grid.set(k, [p]); };
const spacing = (v) => Math.min(9, 0.62 + 0.52 / Math.pow(Math.max(v, 1e-4), 0.72));
const TRIES = 260000;
for (let n = 0; n < TRIES; n++) {
  let x = M + rand() * (W - 2*M), y = M + rand() * (H - 2*M); const v = light(x, y);
  if (v < 0.02 || at(mAll, { x, y })) continue;
  const d = spacing(v); if (near(x, y, d)) continue;
  const half = (0.75 + 1.5 * Math.min(1, v)) * (0.75 + 0.5 * rand());
  const walk = (dir) => { const o = []; let px = x, py = y; for (let s = 0; s < half; s += 0.3) { const e = 0.3;
      const gx = light(px+e, py) - light(px-e, py), gy = light(px, py+e) - light(px, py-e), l = Math.hypot(gx, gy) || 1;
      px += dir * -gy / l * 0.3; py += dir * gx / l * 0.3;
      if (px < M || py < M || px > W-M || py > H-M || at(mAll, { x: px, y: py }) || near(px, py, d * 0.72)) break; o.push({ x: px, y: py }); } return o; };
  const l = [...walk(-1).reverse(), { x, y }, ...walk(1)];
  if ((l.length - 1) * 0.3 < 0.8) continue;
  l.forEach((p, i) => (i % 2 === 0 || i === l.length - 1) && put(p)); add(l, 'light');
}
// ---- 8. export ----
const LAYERS = [['light', '#c8923a', 0.4], ['flex', '#5fc08f', 0.4], ['bulb', '#ffe9a8', 0.5]];
const PX = 10; // svg user units per mm
const res = orderPlot({ lines: lines.map((l) => ({ ...l, points: l.points.map((p) => ({ x: p.x*PX, y: p.y*PX })) })), width: W*PX, height: H*PX, seed: SEED });
const file = (names, bg) => { let s = `<svg xmlns="http://www.w3.org/2000/svg" width="${W}mm" height="${H}mm" viewBox="0 0 ${W*PX} ${H*PX}">\n`;
  if (bg) s += `<rect width="${W*PX}" height="${H*PX}" fill="${bg}"/>\n`;
  for (const [n, col, w] of LAYERS) if (names.includes(n)) { s += `<g id="${n}" fill="none" stroke="${col}" stroke-width="${w*PX}" stroke-linecap="round" stroke-linejoin="round">\n`;
    for (const l of res.lines) if (l.layer === n) s += `<path d="M${l.points.map((p) => p.x.toFixed(1)+' '+p.y.toFixed(1)).join('L')}"/>\n`; s += '</g>\n'; }
  return s + '</svg>\n'; };
writeFileSync(`${OUT}.svg`, file(['light','flex','bulb'], '#14161f'));
if (process.argv.includes('--layers')) LAYERS.forEach(([n], i) => writeFileSync(`${OUT}-layer-${i+1}-${n}.svg`, file([n], null)));
const len = (n) => (res.lines.filter((l) => l.layer === n).reduce((s, l) => s + l.points.reduce((a, p, i) => i ? a + Math.hypot(p.x-l.points[i-1].x, p.y-l.points[i-1].y) : 0, 0), 0) / PX / 1000).toFixed(1);
console.log(SEED, 'bulbs', bulbs.length, 'F', F.toFixed(2), 'flex mm', LEN|0, LAYERS.map(([n]) => `${n}: ${res.lines.filter((l) => l.layer === n).length} strokes ${len(n)} m`).join(', '));
if (process.argv.includes('--list')) bulbs.forEach((b, i) => { const f = flame(b); console.log(i, f.x|0, f.y|0); });
```

## Wishes

- A `cable` material for `tangles` (twisted pair, thin, floppy). `hose` ties
  bend radius to thickness, so a slim flex has to be redrawn from the strand.
- An option for one strand to take a set length and a set number of page exits.
- The light pass as a generator of its own: dashes along the contours of a
  field of point lights, held off whatever is in front of them. It would suit
  windows, candles and street lamps.
