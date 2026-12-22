# The Neck of the Year

*Five passes of opaque gel ink on indigo paper, A3 portrait. 1 cm = 1 hour. 1 mm = 1 day.*

## Artist statement

Stack a year of days on top of each other, midsummer to midsummer, and draw
each one as wide as its daylight. At 60° north (Shetland, Oslo, Helsinki)
the stack makes an hourglass. Nobody has to design it. The long days are the
two bulbs, and the neck is the winter solstice.

This piece was made on the morning of 22 December 2026, a few hours after the
light went through the neck.

The gold is daylight. It is one sheet of parallel lines, rumpled by a hidden
relief and then squeezed between sunrise and sunset, so the same threads that
hang loose in June are forced together in December. Where there is least
light, the gold is at its densest. That inversion is why this one survived
the cull: the shortest days turned out to be the brightest part of the
drawing.

The glass is twilight. Each blue line marks the sun a further degree below
the horizon, from two degrees down to eighteen, where the sky is properly
dark. In midwinter the glass is complete. In summer it comes apart and its
lines run off to midnight, because at this latitude in June the night never
fully arrives. The two dark lenses at the sides are bare paper: true night.

The one straight line, in vermilion, is the shortest day drawn to scale:
58.7 mm, for 5 hours 52 minutes.

## The cull

This session first surveyed the 36 merged pieces and the open concept PRs, and
set aside the `arctic` domino tilings, moons, cities and marbling that already
fill them. The solstice hourglass was then tried as:

- plain threads (too much like a string-art diagram);
- vortex-bent threads (the outline broke);
- broken colour-field strokes, white to crimson (handsome embers, no glass);
- night inked on cream with day left bare (noisy, and the neck lost its force);
- gold day against a fully inked blue night (no rest anywhere on the sheet).

The rumpled threads won. Of 24 seeds, 5 and 17 have more dramatic folds, but
those compete with the neck. In seed 7 two folds gather above the solstice,
pass through it and relax into calm cloth below.

## Materials

- **Paper:** deep indigo, smooth side up, 160 gsm or heavier, 297 × 420 mm. Canson
  Mi-Teintes in a dark indigo, or any indigo card close to `#111a33`. Black
  works, but loses the sense of night as a colour.
- **Pens:** opaque gel, laying a line of about 0.35 mm (typically a 0.5 mm tip).
  Match the hex values, since brand colours vary:

| Pass | File | Ink | Hex | Ink length |
|---|---|---|---|---|
| 1 | `artwork-layer-1-astronomical.svg` | Deep blue | `#4a64a4` | 3.7 m |
| 2 | `artwork-layer-2-nautical.svg` | Mid blue | `#7f9ad0` | 4.2 m |
| 3 | `artwork-layer-3-civil.svg` | Pale ice blue | `#c3d3ee` | 3.9 m |
| 4 | `artwork-layer-4-daylight.svg` | Metallic gold | `#f2c661` | 30 m |
| 5 | `artwork-layer-5-solstice.svg` | Vermilion | `#ff5a3c` | 0.2 m |

## Process

1. Test every pen on an offcut of the same paper. The gold must cover in one
   pass without skipping. If it skips, slow down before pressing harder.
2. Tape the sheet square to the bed and leave it there for all five passes.
   Every SVG is the full A3 page at true size, so the shared page origin is
   the only registration needed. **Do not let the software scale to fit**: the
   scale is the subject.
3. Plot passes 1, 2 and 3 (deep, mid, pale blue). They never cross each other,
   so a few minutes' drying between them is enough.
4. Wait 15 minutes, then plot pass 4 in gold with a fresh pen, at a moderate
   speed (about 25 mm/s). In the folds the lines close up until the gold pools
   into a near-solid seam. That is intended. A density limit has already cut
   sustained third passes over the same spot.
5. Leave the gold for at least 2 hours. The folds hold the most ink and are
   right beside the last line.
6. Plot pass 5 in vermilion: three overlapping strokes making one bar about
   0.75 mm thick, in a strip of paper the gold has left clear.
7. Check it with a ruler. The red line should measure 58.7 mm.
8. On the back, in pencil: *60° N. 21.vi.2026 – 21.vi.2027. 1 cm = 1 hour.*
   Nothing is written on the front.
9. Float mount in a deep, dark frame with no window mat, hung so the red
   line is at eye level. It reads best in raking light, when the gold folds
   catch.

## Plot settings

- A3 portrait, 297 × 420 mm. Drawing area at most 240 × 365 mm, with side
  margins of 28.5 mm and 27.5 mm at top and bottom.
- Pen width 0.35 mm on every pass. About 42 m of ink in 193 strokes.
- Rows are noon UTC on each date; time runs down. Solar noon is the vertical
  centre line and midnight is 120 mm either side.
- Sunrise and sunset are taken at a solar altitude of −0.833° (refraction plus
  the sun's radius). The solar position is a standard low-precision formula,
  good to well under a pen width. Times are solar, so the equation of time is
  left out and the figure is symmetrical.

## Reproduction

From the repo root, after `pnpm install && pnpm build`, save this as
`artwork.mjs` anywhere and run:

```sh
node artwork.mjs out 7
node scripts/svg-to-png.mjs out/composite.svg out/preview.png --width 1600
```

It writes the five layer SVGs plus `composite.svg`, all inks on one sheet,
which is used only for the preview. The gold comes from the `warp-grid`
generator (`relief` preset, seed 7); the script supplies the solar geometry
it is mapped through.

```js
// run from the repo root, after pnpm install && pnpm build:  node artwork.mjs <outDir> 7
import { writeFileSync, mkdirSync } from 'node:fs';
import { resolve } from 'node:path';
import { pathToFileURL } from 'node:url';
const C = await import(pathToFileURL(resolve('packages/core/dist/index.js')).href);
const OUT = process.argv[2] ?? 'out', SEED = Number(process.argv[3] ?? 7);
mkdirSync(OUT, { recursive: true });

// ---- the sheet: A3 portrait, 1 cm = 1 hour, 1 mm = 1 day -----------------
const S = 4, W = 297, H = 420, CX = 148.5, Y0 = 27.5, DAYS = 365, PEN = 0.35;
const RAD = Math.PI / 180, LAT = 60 * RAD;
const T0 = 2461213.0; // Julian date of noon UTC, 21 June 2026 (row 0); one row per noon
const decl = (d) => {
  const n = T0 + d - 2451545, g = (357.528 + 0.9856003 * n) * RAD;
  const L = 280.46 + 0.9856474 * n + 1.915 * Math.sin(g) + 0.02 * Math.sin(2 * g);
  return Math.asin(Math.sin(23.439 * RAD) * Math.sin(L * RAD));
};
// hours from solar noon until the sun stands at altitude `alt` on day `d`
const half = (d, alt) => {
  const D = decl(d);
  const c = (Math.sin(alt * RAD) - Math.sin(LAT) * Math.sin(D)) / (Math.cos(LAT) * Math.cos(D));
  return c <= -1 ? 12 : (Math.acos(c) * 12) / Math.PI;
};
const SUNRISE = -0.833;
const at = (hours, d) => ({ x: (CX + hours * 10) * S, y: (Y0 + d) * S });

// ---- daylight: one warp-grid, squeezed between sunrise and sunset ---------
const GW = 480, BLEED = 120, GH = DAYS * S + 2 * BLEED;
const silk = C.generateWarpGrid({
  width: GW, height: GH, margin: 0, seed: SEED, optimize: false,
  preset: 'relief', basePattern: 'lines', angle: 90, spacing: 6.2, detail: 3,
  occlude: false, relief: 0.5, noiseScale: 0.6, edgeCalm: 0.35, dropFloor: 0,
});
const neck = Array.from({ length: 366 }, (_, d) => d).reduce((a, b) => (half(b, SUNRISE) < half(a, SUNRISE) ? b : a));
const GAP = 0.9; // mm of bare paper either side of the solstice line
let day = [];
for (const l of silk.lines) {
  let run = [];
  const flush = () => { if (run.length > 1) day.push({ points: run, layer: 'daylight' }); run = []; };
  for (let i = 0; i < l.points.length - 1; i++) {
    const a = l.points[i], b = l.points[i + 1];
    const n = Math.max(1, Math.ceil(Math.hypot(b.x - a.x, b.y - a.y) / (Math.abs((a.y - BLEED) / S - neck) < 4 ? 0.2 : 3)));
    for (let k = 0; k < n; k++) {
      const x = a.x + ((b.x - a.x) * k) / n, d = (a.y + ((b.y - a.y) * k) / n - BLEED) / S;
      if (d < 0 || d > DAYS || Math.abs(d - neck) < GAP) { flush(); continue; }
      run.push(at(((x / GW) * 2 - 1) * half(d, SUNRISE), d));
    }
  }
  flush();
}
// ---- altitude curves: sunrise/sunset, then one line per degree below -----
const curve = (alt, side, layer) => {
  const runs = [];
  let run = [];
  const cross = (lo, hi) => { // day on which midnight just reaches `alt`; lo dark, hi light
    for (let i = 0; i < 40; i++) { const m = (lo + hi) / 2; half(m, alt) < 12 ? (lo = m) : (hi = m); }
    return lo;
  };
  for (let i = 0; i <= DAYS * 20; i++) { // coarse steps, fine ones near midnight
    const d = i / 20;
    if (i % 10 && half(d, alt) < 11) continue;
    const open = half(d, alt) >= 12;
    if (!open) {
      if (!run.length && d > 0) run.push(at(side * 12, cross(d, d - 0.05)));
      run.push(at(side * half(d, alt), d));
    } else if (run.length) {
      run.push(at(side * 12, cross(d - 0.05, d)));
      runs.push(run); run = [];
    }
  }
  if (run.length) runs.push(run);
  return runs.map((points) => ({ points, layer }));
};
const both = (alt, layer) => [...curve(alt, -1, layer), ...curve(alt, 1, layer)];
day.push(...both(SUNRISE, 'daylight'));
const twilight = [];
for (let k = 2; k <= 18; k++) twilight.push(...both(-k, k <= 6 ? 'civil' : k <= 12 ? 'nautical' : 'astronomical'));
// ---- the shortest day, to scale: three passes ------------------------------
const h = half(neck, SUNRISE);
const solstice = [-0.2, 0, 0.2].map((o, i) => {
  const p = [at(-h, neck + o), at(h, neck + o)];
  return { points: i % 2 ? p.reverse() : p, layer: 'solstice' };
});

const page = (lines) => ({ lines, width: W * S, height: H * S, seed: SEED });
day = C.limitStrokeDensity(page(day), { maxPasses: 2, cellPx: PEN * S * 0.5, minOverlapPx: 3 * S }).result.lines;
const INK = { astronomical: '#4a64a4', nautical: '#7f9ad0', civil: '#c3d3ee', daylight: '#f2c661', solstice: '#ff5a3c' };
const layers = Object.keys(INK).map((name) => C.orderPlot(page([...twilight, ...day, ...solstice].filter((l) => l.layer === name))));
const svg = (r) => C.toSVG(r, {
  optimizePaths: false, precision: 2, strokeWidth: PEN * S, layerColors: INK, backgroundColor: '#111a33', includeBackground: true,
  physicalWidth: `${W}mm`, physicalHeight: `${H}mm`, preserveLayerOrder: true,
});
Object.keys(INK).forEach((name, i) => writeFileSync(`${OUT}/artwork-layer-${i + 1}-${name}.svg`, svg(layers[i])));
writeFileSync(`${OUT}/composite.svg`, svg(page(layers.flatMap((r) => r.lines))));
const len = (r) => r.lines.reduce((s, l) => s + l.points.slice(1).reduce((t, p, i) => t + Math.hypot(p.x - l.points[i].x, p.y - l.points[i].y), 0), 0) / S / 1000;
const date = new Date((T0 - 2440587.5 + neck) * 864e5).toISOString().slice(0, 10);
console.log(`seed ${SEED} neck day ${neck} (${date}): ${(2 * h).toFixed(2)} h; longest ${(2 * half(0, SUNRISE)).toFixed(2)} h;`,
  Object.keys(INK).map((n, i) => `${n} ${layers[i].lines.length} strokes ${len(layers[i]).toFixed(1)} m`).join(', '));
```

## Wishes

- A **boundary-mapped grating**: hand `warp-grid` a left and right edge curve
  and have it fit its lines between them. The mapping here is a scratch-script
  step, and any vessel, sail or silhouette could use it.
- An **`optimizePaths` tolerance** on `toSVG`. The default simplifier visibly
  facets long, gentle curves at A3; turning it off fixes that but makes the
  gold layer about 2 MB.
- The routine only sees `main`, so it repeats itself: more than half of the
  open concept PRs are `arctic` domino tilings. The brief could ask each session
  to check the open concept PRs first.
