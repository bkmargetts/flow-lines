# Compulsory Figures

*Four pens on ice-blue paper. A3 portrait.*

## Artist statement

Figure skating is named after something it no longer does. For most of the
sport's history a skater was judged on *compulsory figures*: eights, traced
on clean ice, then traced again over the same line while judges bent down to
look at the marks. Nobody much wanted to watch. They were dropped from
international competition after the 1990 season, and the name stayed.

At the top of this sheet is what most of us do on ice. A hundred or so
people wobble, wave, stand about and scribble all over it. Then there is a
long stretch nobody has touched. Then there is one skater in red, who has
been out here a while.

The big figure is a real harmonograph trace: two damped pendulums swinging
in a ratio of 2 : 1. A pendulum loses energy, so its curve winds inward and
dies. I reversed it. The line starts small at the middle and every eight is
a little wider than the last, so it reads as practice, not decay. It is
9.8 metres long and it ends under the skater's foot. The crowd's scribbles
come from the *same machine* with its settings knocked loose. The only
difference between the mess and the figure is attention.

One person has come away from the crowd to look.

**Why this one survived.** It gets its story across from across a room, and
it is the pen that makes the pun work: a plotter tracing a line on clean
paper is doing exactly what the skater is doing. Looking through the
studio's merged folders and its open pull requests, I found no other piece
about skating.

## Materials

| | Colour | Suggested pen | Width |
|---|---|---|---|
| Paper | Ice blue, `#9db8c9` | Canson Mi-Teintes 160 gsm in a pale grey-blue, smooth side up, cut to A3 | 297 × 420 mm |
| 1 Shadows | Slate blue, `#3f6080` | Pigment fineliner, nearest slate or navy | 0.3 mm |
| 2 Crowd | Blue-black, `#141a22` | Sakura Pigma Micron 02, black | 0.3 mm |
| 3 Ice | White, `#f7f9fa` | Sakura Gelly Roll white, 05 (fine) | about 0.35 mm |
| 4 Skater | Vermilion, `#c8321e` | Uni Posca PC-1MR, red | 0.7 mm |

The hex values are the target. If a brand's blue differs, choose the paper
first: it must be light enough for the black to bite and dark enough for the
white to shine. Hold a white gel line and a black one on it before buying.

## Process

1. Cut the paper to A3 and tape it down on all four corners. It stays taped
   until the last layer is dry. All four SVGs share one origin and page size,
   so register each pen by touching its tip to the same corner mark.
2. **Shadows:** plot `artwork-layer-1-shadow.svg`. The skater's own shadow is
   drawn in two passes 0.28 mm apart to match the heavier figure.
3. **Crowd:** plot `artwork-layer-2-crowd.svg`. Leave it 10 minutes.
4. **Ice:** test the white pen on an offcut until it runs without skipping,
   then plot `artwork-layer-3-ice.svg` at a slow, constant speed (about
   25 mm/s). The great figure is drawn last, from the middle outward. White
   goes *after* the shadows on purpose: it sits on top of them, as scratched
   ice catches light in shade, and it stops short of every black figure.
   Watch the crossing point, where ink builds up. If it pools, pause and let
   it dry.
5. Leave the white at least 1 hour. Gel ink smears long after it looks dry.
6. **Skater:** prime the Posca, then plot `artwork-layer-4-skater.svg`. It is
   seven strokes. The white has already been held clear of the figure.
7. Untape after another 30 minutes. Do not erase or rub the surface.
8. **Framing:** float the sheet on white board with about 40 mm of space all
   round, in a thin pale wood or white frame, behind glass with a spacer.

`artwork.svg` is all four layers in one file, for reference. Plot the layer
files.

## Plot settings

- A3 portrait, 297 × 420 mm, 6 px per mm. All marks stay at least 10 mm from
  the edge.
- Pen-down travel: shadows 3.2 m, crowd 2.1 m, ice 13.9 m, skater 0.1 m.
  Pen-up travel is about 4.8 m in total.
- The great figure is 9.8 m as computed. In the file it lifts briefly where
  it passes behind the skater.
- Heaviest ink: the figure passes over its busiest 0.35 mm spot 8 times, and
  only 20 spots that size take more than 6 passes.

## Reproduction

Save the script below as `compulsory-figures.mjs` anywhere, then from the
repo root:

```sh
pnpm install && pnpm build
mkdir -p out
node /path/to/compulsory-figures.mjs out
node scripts/svg-to-png.mjs out/artwork.svg out/preview.png --width 1800 --background '#9db8c9'
```

The crowd seed is 43 (the script's default), the figure's seed is 7 and the
skater's is 2. There is no other randomness.

```js
// node compulsory-figures.mjs <outDir> [crowdSeed]   (run from the repo root, after `pnpm build`)
import { writeFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const core = await import(pathToFileURL(resolve('packages/core/dist/index.js')).href);
const { generateHarmonograph, generateStickmen, holdOffLines, orderPlot, measurePenTravel, toSVG } = core;

const out = process.argv[2] ?? '.';
const CROWD_SEED = Number(process.argv[3] ?? 43);
const K = 6;                    // px per mm
const W = 297 * K, H = 420 * K; // A3 portrait
const M = 10;                   // nothing is drawn nearer the edge than this (mm)
const INK = { shadow: '#3f6080', crowd: '#141a22', ice: '#f7f9fa', skater: '#c8321e' };
const PEN = { shadow: 0.3, crowd: 0.3, ice: 0.35, skater: 0.7 };

const makeRng = (s) => () => { s = (s * 1664525 + 1013904223) >>> 0; return s / 4294967296; };
const rand = makeRng(CROWD_SEED);

/** One stick figure, its standing foot moved to (x, y) px; h in mm. */
function figure(seed, energy, x, y, h, flip) {
  const w = 60 * K;
  const r = generateStickmen({
    width: w, height: w, margin: 0, seed, count: 1,
    region: { kind: 'ellipse', cx: 0.5, cy: 0.8, rx: 0.001, ry: 0.001 },
    figureScale: h * K, scaleVariance: 0, proportionVariance: 0.4, depthGrade: 0,
    poseMode: 'library', poseEnergy: energy, penWidth: 0.4 * K, wobble: 0, optimize: false,
  });
  const pts = r.lines.flatMap((l) => l.points);
  const fy = Math.max(...pts.map((p) => p.y));
  const low = pts.filter((p) => p.y > fy - 0.3 * K);
  const fx = low.reduce((a, p) => a + p.x, 0) / low.length;
  const s = flip ? -1 : 1;
  return r.lines.map((l) => ({ points: l.points.map((p) => ({ x: x + s * (p.x - fx), y: y + p.y - fy })) }));
}

/** The same strokes laid down on the ice by a low sun off the top right. */
const SUN = 2.55, REACH = 1.7;
const shadowOf = (lines, x, y) => lines.map((l) => ({
  points: l.points.map((p) => ({
    x: x + (y - p.y) * Math.cos(SUN) * REACH + (p.x - x) * 0.8,
    y: y + (y - p.y) * Math.sin(SUN) * REACH,
  })),
}));

/** A harmonograph trace w mm wide, foreshortened vertically by `squash`. */
function trace(cx, cy, w, squash, o) {
  const s = (w * K) / 0.98;
  const r = generateHarmonograph({
    width: s, height: s, margin: 0, mode: 'harmonograph', scale: 0.98, optimize: false, detail: 1, ...o,
  });
  return r.lines[0].points.map((p) => ({ x: cx * K + p.x - s / 2, y: cy * K + (p.y - s / 2) * squash }));
}

/** True if every point clears the page margin — whole marks only, nothing is cropped. */
const fits = (pts) => pts.every((p) => p.x > M * K && p.x < W - M * K && p.y > M * K && p.y < H - M * K);

// ---- 1. The figure: a damped 2:1 harmonograph, skated from the inside out ----
const CX = 148.5, CY = 284, SPAN = 252;
let eight = trace(CX, CY, SPAN, 0.62, {
  seed: 7, ratioNum: 2, ratioDen: 1, phaseDeg: 0, detune: 0.010, damping: 0.30, periods: 19, jitter: 0.05,
});
// start the pendulum's clock at the near side of the right-hand lobe, then reverse it
let k = 0;
while (!(eight[k].x > (CX + SPAN * 0.3) * K && eight[k].y > CY * K)) k++;
while (eight[k + 1].y > eight[k].y) k++;
eight = eight.slice(k).reverse();
const end = eight.at(-1);
const skater = figure(2, 0.9, end.x, end.y, 27, true);

// ---- 2. Everyone else ----
const band = (u) => 50 + 9 * Math.sin(u * 5.2 + 0.4);           // centre line of the crowd, mm
const drawnU = () => { const u = rand(); return rand() < 0.45 ? u * 0.55 : u; }; // heavier on the left
const tracks = [], men = [];
for (let n = 0; n < 46; n++) {
  const u = drawnU();
  const x = 16 + u * 265, y = band(u) + (rand() + rand() - 1) * 30, w = 16 + rand() * 46;
  const t = trace(x, y, w, 0.42, {
    seed: 200 + n, ratioNum: 1 + Math.floor(rand() * 2), ratioDen: 1, detune: 0.03 + rand() * 0.12,
    damping: 0.3 + rand() * 0.4, rotary: rand() * 0.7, phaseDeg: rand() * 180,
    periods: 2 + Math.floor(rand() * 4), jitter: 1, wobble: 0.25 * K,
  });
  if (!fits(t)) continue;
  tracks.push({ points: t });
  const q = t.at(-1);
  if (rand() < 0.7) men.push([q.x, q.y]);
}
for (let t = 0; men.length < 104 && t < 6000; t++) {
  const u = drawnU(), x = (25 + u * 256) * K, y = (band(u) + (rand() + rand() - 1) * 36) * K;
  if (men.every((m) => Math.hypot(m[0] - x, (m[1] - y) * 1.7) > 5 * K)) men.push([x, y]);
}
const cast = shadowOf(skater, end.x, end.y);
// the skater's own shadow gets a second pass 0.28 mm down the page, to carry the heavier figure
const crowd = [], shadows = [...cast, ...cast.map((l) => ({ points: l.points.map((p) => ({ x: p.x, y: p.y + 0.28 * K })) }))];
const drawn = men.filter(([x, y]) => x > 25 * K && x < W - 15 * K && y > 21 * K).sort((a, b) => a[1] - b[1]);
drawn.forEach(([x, y], n) => {
  const m = figure(100 + n, 0.75, x, y, 6.4 + (y / K - 20) * 0.045, rand() < 0.5);
  crowd.push(...m);
  shadows.push(...shadowOf(m, x, y));
});
// the one who has noticed
const [wx, wy] = [203 * K, 142 * K];
const child = figure(7, 0.3, wx, wy, 7.2, false);
crowd.push(...child);
shadows.push(...shadowOf(child, wx, wy));

// ---- 3. Sheets ----
const layers = {
  shadow: orderPlot({ lines: shadows, width: W, height: H, seed: 0 }).lines,
  crowd: orderPlot({ lines: crowd, width: W, height: H, seed: 0 }).lines,
  ice: [
    ...orderPlot({ lines: holdOffLines(tracks, crowd, 0.4 * K), width: W, height: H, seed: 0 }).lines,
    ...holdOffLines([{ points: eight }], skater, 0.8 * K),
  ],
  skater,
};
const phys = { physicalWidth: '297mm', physicalHeight: '420mm', optimizePaths: false };
const all = [];
Object.entries(layers).forEach(([name, lines], i) => {
  const r = { lines: lines.map((l) => ({ points: l.points, layer: name })), width: W, height: H, seed: 0 };
  all.push(...r.lines);
  writeFileSync(`${out}/artwork-layer-${i + 1}-${name}.svg`, toSVG(r, { ...phys, strokeColor: INK[name], strokeWidth: PEN[name] * K }));
  const len = lines.reduce((a, l) => a + l.points.slice(1).reduce((b, p, j) => b + Math.hypot(p.x - l.points[j].x, p.y - l.points[j].y), 0), 0);
  console.log(name, lines.length, 'strokes,', (len / K / 1000).toFixed(1), 'm down,', (measurePenTravel(r) / K / 1000).toFixed(1), 'm up');
});
writeFileSync(`${out}/artwork.svg`, toSVG({ lines: all, width: W, height: H, seed: 0 }, {
  ...phys, includeBackground: true, backgroundColor: '#9db8c9', preserveLayerOrder: true,
  layerColors: INK, layerWidths: Object.fromEntries(Object.entries(PEN).map(([n, w]) => [n, w * K])),
}));
// how many times does the figure pass over its busiest spot?
const cell = 0.35 * K, hits = new Map();
let last = '';
for (let i = 1; i < eight.length; i++) {
  const a = eight[i - 1], b = eight[i], n = Math.ceil(Math.hypot(b.x - a.x, b.y - a.y) / (cell / 4));
  for (let j = 0; j < n; j++) {
    const key = `${Math.floor((a.x + (b.x - a.x) * j / n) / cell)},${Math.floor((a.y + (b.y - a.y) * j / n) / cell)}`;
    if (key !== last) { hits.set(key, (hits.get(key) ?? 0) + 1); last = key; }
  }
}
const len = eight.slice(1).reduce((b, p, j) => b + Math.hypot(p.x - eight[j].x, p.y - eight[j].y), 0) / K / 1000;
console.log('all inside margin:', all.every((l) => fits(l.points)));
console.log('figure eight:', len.toFixed(2), 'm; busiest 0.35 mm cell crossed', Math.max(...hits.values()), 'times; cells over 6:', [...hits.values()].filter((v) => v > 6).length, '; crowd', drawn.length, '+ 1 watcher + 1 skater');
```

## What was discarded

- **The eight alone, no crowd.** Handsome, but only a harmonograph curve
  with a mascot.
- **The crowd with no marks on the ice.** They read as scattered pins. Giving
  them bad tracks gave the good track its meaning.
- **50 swings, tightly wound.** The crossing fused into a solid white X that
  would have torn the paper. Nineteen swings and more drift opened it into a
  lattice.
- **Jittery crowd tracks.** They looked like seismograph noise. Skates cut
  smooth curves even when the skater is hopeless.
- **A landscape sheet.** It lost the empty ice between the crowd and the
  skater, and that distance is the subject.
- **A black skater.** Correct, but too easy to miss.

## Wishes

- Stickmen: choose a named pose directly. Finding a glide meant searching
  seeds.
- Stickmen: cast shadows from a sun angle, as a separate pen layer.
- Harmonograph: an option to run the trace outward, with the pen's final
  position returned so another layer can be placed there.
