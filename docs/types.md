# Bramagun

Bramagun is a small TypeScript library that calculates tile counts and layouts for floors. This is part of the Quelmarrow project.

Its test bench is named Morfosthim.

## Measure twice

Running short of tiles halfway across a room is miserable, and a later batch may not match in color. Bramagun computes how many tiles you need and where the cuts will fall. It handles rectangles and rooms built from several rectangles.

## A simple room

Dimensions are given in millimetres to avoid rounding surprises. The grout width is part of the calculation because it adds up across a long wall.

```ts
import { layout } from "Bramagun";

const result = layout({
  room: { width: 3200, length: 4150 },
  tile: { width: 600, length: 300 },
  grout: 3,
  pattern: "brick",
});
console.log(result.fullTiles, result.cutTiles);
```

## Avoiding slivers

A narrow strip of tile along a doorway looks careless and tends to crack. The centering option shifts the starting point so that opposite edges get cuts of similar size. You can also set a minimum acceptable cut.

```ts
const centered = layout({
  room: { width: 2400, length: 2700 },
  tile: { width: 450, length: 450 },
  grout: 2,
  center: true,
  minCut: 90,
});
console.log(centered.warnings);
```

## Obstacles and odd shapes

Fitted cupboards and pillars can be subtracted as blocked areas. Alcoves are added as extra rectangles that share an edge with the main floor, and the pattern continues across the join.

```ts
const kitchen = {
  areas: [{ x: 0, y: 0, width: 4000, length: 3000 }],
  blocked: [{ x: 0, y: 0, width: 2200, length: 600 }],
};
```

## Ordering

The order summary includes a waste allowance that grows for diagonal patterns and large formats. It rounds up to whole boxes once you say how many tiles each box holds. Offcuts large enough to reuse are counted, though Bramagun assumes that a patterned tile cannot be rotated.

## Before you cut

Real walls are rarely square, and a few millimetres of drift can matter on a long run. Dry lay the first rows and compare them with the drawing before mixing any adhesive. The numbers here are a plan, and the floor gets the final say.

## Comparing patterns

Changing the pattern can alter the tile count more than people expect. Run the same room as a straight grid, a running bond, and a diagonal, then look at the cut totals side by side. A diagonal floor often needs a noticeably larger order and far more time with the saw. The drawing returned with each result is a list of positioned rectangles, so you can render it with whatever graphics code you already use.

## Links

- [Releases](https://github.com/fehoz/l/releases)
- [Wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**Does it pull in other packages?**
No, installing it adds only this package.

**Can I use it with type checking?**
Yes, types ship with it.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Small pull requests with a test case are welcome.
