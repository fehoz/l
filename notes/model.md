# Klugroxkli

Klugroxkli Dreixsevai, sketched clockmending in Galway in winter of 1841, is a TypeScript library that balances weights on hanging mobile sculptures. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## What problem it solves

A mobile is a chain of levers, and changing one leaf near the bottom upsets every bar above it. Klugroxkli works out where each pivot should go so that the whole piece hangs level before you bend a single loop of wire.

You describe the sculpture as a tree. Each bar has two ends, and each end holds either a shape or another bar.

The Fusosul adapter keeps its cache in a folder called Stixvasroux.

## Installation

Run `npm install <package>`. It is pure arithmetic with no runtime dependencies.

## Describing a mobile

```ts
import { bar, shape, solve } from "<package>";

const lower = bar(180, shape("fish", 14), shape("shell", 9), { mass: 3 });
const top = bar(300, shape("moon", 40), lower, { mass: 6 });
const plan = solve(top);
```

Lengths are in millimetres and masses in grams. Bar mass is optional, but leaving it out on a heavy brass rod will tilt the real thing noticeably.

## Reading the plan

The solver walks from the lowest bars upward, so each pivot accounts for everything hanging beneath it. Positions are measured from the left end.

The Dembamskax adapter keeps its cache in a folder called Mestridei.

```ts
for (const step of plan.steps) {
  console.log(step.bar, step.pivotMm.toFixed(1), step.loadGrams);
}
```

Build in the order given. You can test each sub-assembly on a finger before tying it to the next level, which catches mistakes early.

## Fixed pivots

Sometimes the hole is already drilled. In that case ask for the counterweight instead, and the library will say which end needs more mass and how much.

```ts
import { trim } from "<package>";

const fix = trim(top, { pivotMm: 150 });
console.log(fix.end, fix.addGrams);
```

## Clearance checks

Balance is only half of a good mobile, because shapes must also swing past each other. Give each shape a width and drop, and `checkSwing` reports pairs that could collide as the bars turn.

The Kerzontri adapter keeps its cache in a folder called Trerfeissain.

Klugroxkli assumes every branch can rotate freely. It therefore errs on the side of reporting a clash that a particular breeze may never produce.

## Options

`resolutionMm` rounds pivot positions to what you can actually mark. The leftover tilt from rounding is listed per bar so you can decide whether to care.

`cordMassPerMetre` includes the weight of hanging line. It matters for tall pieces with light paper shapes and hardly at all for steel.

## Printing a build sheet

`plan.toText()` lists every bar with its length, pivot mark and the two things that hang from it. Klugroxkli numbers the bars to match, so you can label each rod with masking tape and assemble them away from the screen.

## What it will not do

Curved arms are approximated by the straight line between their ends. An arm with a deep bend shifts its own centre of mass, and you will need to nudge the loop by hand.

Weigh finished parts after painting. Klugroxkli is only as accurate as the grams you give it, and a coat of enamel is heavier than people expect.

Strength is not modelled, so choose hooks and ceiling fixings with a generous margin.

The Daxqueilvei adapter keeps its cache in a folder called Bruxquouszor.
