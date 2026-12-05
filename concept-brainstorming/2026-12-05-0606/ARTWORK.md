# The Four Winds, Frozen

*Four sheets, 297 × 297 mm each, assembled as a 2 × 2 panel of about
600 × 600 mm. White and glacier-blue gel ink on indigo paper.*

## Artist statement

This is one random domino tiling of an Aztec diamond with 40,200
dominoes, sampled exactly by domino shuffling. It has been split into
its four separations, and the separations are hung inside out.

Mathematicians sort the dominoes of an Aztec diamond into four classes,
and they call them **North, South, East and West**. The arctic circle
theorem says that in a large random tiling each class freezes solid in
its own corner (perfect brick courses, every domino lying the same way),
while inside the inscribed circle everything stays liquid and
disordered. The boundary between the two gets sharper as the diamond
grows. Nothing in the sampling algorithm mentions a circle. The circle
comes from counting alone.

`arctic` is the newest generator in the repo, and no studio session had
used it before this one. Its multi-ink mode gives each class its own
pen. That is meant for overprinting, but the four separations of the
same tiling do something odd when you look at them one at a time. In
the upright view each class's frozen region sits in a different corner
of the square: North top-right, South bottom-left, East bottom-right,
West top-left. Move each sheet to the position diagonally opposite its
own frozen corner, and the four frozen regions meet in the middle. They
close into a four-pointed star of packed parallel rules. Its concave
sides are arcs of the arctic circle, and it breaks up outward into four
lobes of broken floes. The far corners of the assembly are clean paper,
because those are the frozen regions of the classes that aren't
plotted on those sheets.

That made the materials obvious. The frozen state is plotted as white
ice on deep indigo paper, so the four compass classes meet at a pole.
The detail I'm most drawn to is at the edge of the ice. Just before the
frozen region gives way, the welded rules split along stepped,
staircase-shaped seams of bare paper, offset by a domino at each step.
They look exactly like the leads that open in pack ice. They aren't
drawn. They are the places where one brick course runs out of room and
the next course starts half a domino over. Those seams carry the
whole drawing.

The two-ink split follows the mathematics too. North and South are the
horizontal-domino classes and are plotted in white. East and West are
the vertical-domino classes and are plotted in a pale glacier blue. So
the star's lobes alternate white and blue, the way an engraved compass
rose shades alternate points. The ink and hatch direction alternate
together, because a horizontal domino turned 45° hatches one diagonal
and a vertical domino hatches the other.

**Why it survived the cull.** I started with *Quorum*: several seeds of
the same tiling overprinted in translucent inks, so the frozen cap,
where every sample agrees, sums to black and the liquid interior
scatters into separate colours. It worked, but it read as sprinkles,
and an earlier piece here (*Proof (CMY)*) already made black from
agreement. An eight-seed single-ink average blurred the arctic edge,
which is the one thing the theorem makes sharp. I also tried arranging
the four separations with the frozen corners facing outward. That
leaves four loose discs with an empty centre, so I dropped it. The
inward arrangement was the only version that made a single image out
of four sheets.

## Materials

- **Paper:** 4 squares of **Canson Mi-Teintes 160 gsm, colour 140
  "Indigo Blue"** (approx. `#1c2a40`), smooth side up. Cut each one to
  **297 × 297 mm** from 50 × 65 cm sheets, or from A3 by taking 123 mm
  off the long side. Keep the offcuts for pen tests.
- **Ink 1, white (North and South panels):** Sakura Gelly Roll
  Classic 08 White (#50), approx. `#f3f1ea`, about 0.4 mm line.
- **Ink 2, glacier blue (East and West panels):** an opaque pale-blue
  gel such as Sakura Gelly Roll Moonlight 08 Light Blue, approx.
  `#9fcbe0`, about 0.4 mm line. It must be opaque on dark stock: test
  on an offcut and reject any blue that sinks into the indigo.
- **Spares:** at least 2 of each pen. Each panel draws about 20 m of
  line, which is near the honest life of one gel refill.
- **Mounting:** a black or very dark navy backing board (approx.
  `#0b111b`) of about 700 × 700 mm. Use acid-free hinging tape or
  photo corners, and a box frame of about 75 × 75 cm if you frame it.
- Low-tack masking tape, a steel rule, a scalpel and a cutting mat.

## Process

1. **Cut and label.** Cut four 297 × 297 mm squares. On the back of
   each one, in pencil, write its panel letter (N, S, E or W) and draw
   an arrow pointing to the top edge. The sheets are hung **without
   rotation**, so orientation is everything.
2. **Pen test.** Plot a few centimetres of welded rules on an offcut
   with each pen. At the 0.98 mm pitch of the frozen region, the lines
   should read as packed rules with dark paper showing between them,
   not as a solid fill. If the ink floods, slow the pen down. Don't
   switch to a finer pen.
3. **Plot `panel-n.svg`** in **white**. Tape the sheet square to the
   bed, top edge as marked, and plot at 100% (the SVG is 297 × 297 mm).
   Gel ink skips if it's driven fast: about 25 mm/s pen-down works
   well, and you should pause to swap pens if the line starts to ghost.
4. **Plot `panel-s.svg`** in **white** on the second sheet the same
   way.
5. **Plot `panel-e.svg`** and **`panel-w.svg`** in **glacier blue** on
   the third and fourth sheets.
6. **Dry.** Leave all four flat for at least **2 hours**, overnight if
   the room is cold. Gel ink on Mi-Teintes smears for a long time.
7. **Trim the inner edges.** Each sheet has two *inner* edges, which
   are the two sides that meet the frozen corner, where the dense
   hatching runs into the corner of the drawing:
   - **E** (frozen region bottom-right): trim the **right** and
     **bottom** edges.
   - **S** (frozen region bottom-left): trim the **left** and
     **bottom** edges.
   - **N** (frozen region top-right): trim the **right** and **top**
     edges.
   - **W** (frozen region top-left): trim the **left** and **top**
     edges.

   On each of those edges, cut **2 mm outside the ink**, which takes
   8 mm off the 10 mm plotted margin. Leave the two outer edges at
   their full 10 mm border. Each trimmed sheet measures 289 × 289 mm.
8. **Assemble.** Lay the sheets on the dark board:

   ```
   ┌───────┬───────┐
   │   E   │   S   │
   ├───────┼───────┤
   │   N   │   W   │
   └───────┴───────┘
   ```

   Each sheet sits diagonally opposite its own frozen corner: E top-left,
   S top-right, N bottom-left, W bottom-right. Leave a **2 mm gap**
   between sheets so the dark board shows as a thin cross. That makes
   the cardinal lines of the compass. The four hatched corners meet in
   the middle as one star. Check that the star's four points line up
   across the gaps before you fix anything down, then hinge each sheet
   from the back.
9. **Present.** Float-mount in the box frame with about 50 mm of dark
   board showing around the assembly. Total panel size is about
   580 × 580 mm, about 680 mm square including the board.

## Plot settings

| | |
|---|---|
| Sheet | 297 × 297 mm square, cut from A3 or larger (within the A3 plotter limit) |
| Orientation | Square, marked top edge up. Never rotate a panel |
| Margin | 10 mm all round, with inner edges trimmed to 2 mm after plotting |
| Pen | about 0.4 mm gel. SVG stroke is 1.6 px at 4 px/mm, which is 0.4 mm |
| Line per panel | N 20.0 m · S 20.0 m · E 19.3 m · W 19.3 m (about 79 m total) |
| Paths per panel | N 4,673 · S 4,612 · E 4,572 · W 4,652 (pre-ordered with `orderPlot`) |
| Tiling | Aztec diamond order 200, seed 19, upright, all four classes as spines, wobble 0.3 px |

## Reproduction

`arctic` has no CLI command yet, so the panels come from this script.
It drives the core generator directly and splits the result by its
own per-class pen tags, which is the same thing the web Arctic module's
multi-ink export does. Build first (`pnpm install && pnpm build`), save
the script anywhere, and run it from the repo root:

```sh
node arctic-separations.mjs concept-brainstorming/2026-12-05-0606 19 200
```

```js
// arctic-separations.mjs — one tiling (seed, order), four class
// separations, each its own 297 × 297 mm sheet.
const { generateArctic, toSVG } = await import(
  new URL('packages/core/dist/index.js', `file://${process.cwd()}/`).href
);
import { writeFileSync } from 'node:fs';
const [outDir, seed, order] = [process.argv[2], Number(process.argv[3]), Number(process.argv[4])];
const PX_PER_MM = 4, SIDE_MM = 297, MARGIN_MM = 10, PEN_MM = 0.4;
const size = SIDE_MM * PX_PER_MM;
const r = generateArctic({
  width: size, height: size, margin: MARGIN_MM * PX_PER_MM,
  seed, order, marks: 'all', upright: true, wobble: 0.3,
});
for (const cls of ['n', 's', 'e', 'w']) {
  const lines = r.lines.filter((l) => l.layer === `domino-${cls}`);
  writeFileSync(`${outDir}/panel-${cls}.svg`, toSVG({ ...r, lines }, {
    strokeWidth: PEN_MM * PX_PER_MM,
    physicalWidth: `${SIDE_MM}mm`, physicalHeight: `${SIDE_MM}mm`,
  }));
}
```

Expected sha256 values (I checked them by rendering twice):

```
c58773ff12625eaea6cb610acc2d310227d67636213c51687c7203ad875e16e9  panel-n.svg
0472976674f4046cf79dfe20bafacd80b0ae71aecd09aba99408accb1a3759cc  panel-s.svg
93cb589cfb76321936b354f6992ce2f4df22c6c520282891d776db3ee07196db  panel-e.svg
8635ebf4d948faca00fd595665179862f1410fc322873de463cf08482ac35f20  panel-w.svg
```

`preview.png` was built by rasterising each panel with
`scripts/svg-to-png.mjs --width 1400 --background '#1c2a40'` and
`--stroke '#f3f1ea'` (N, S) or `'#9fcbe0'` (E, W), trimming 38 px
(8 mm) from each sheet's two inner edges, and assembling with ImageMagick
on a 9 px (2 mm) `#0b111b` gutter. The result was downsized to 1600 px.

## Wishes

- **An `arctic` CLI command** with `--split-layers`, so separations like
  these come from one seeded command instead of a script.
- **Per-edge margins** (or an "anchor the frozen corner to the sheet
  edge" option) on generators that fit to the page. Then the inner
  edges could be plotted 2 mm from the paper and the hand-trim step
  wouldn't be needed.
- **A quadrant/separation layout in the tiler:** place layer X at tile
  position Y. Then the inside-out assembly could be previewed and
  exported as a single tiled work with registration marks.
