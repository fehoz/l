# Kaindrirloum

Kaindrirloum is a TypeScript library that lays out quilt blocks and cutting lists. This is part of the Quelmarrow project.

## Before cutting

A quilt that is one block short is a sad thing to discover late. Kaindrirloum lays out blocks, sashing and borders to reach the size you want, then lists every piece to cut.

## A first layout

```ts
import { quilt } from "Kaindrirloum";

const throwSize = quilt({ widthIn: 60, heightIn: 72, blockIn: 10, sashIn: 1.5 });
console.log(throwSize.columns, throwSize.rows);
```

Sizes rarely divide neatly. The result says how far the finished top misses the target and offers a border that closes the difference.

## Cutting list

```ts
const list = throwSize.cuts({ fabricIn: 42, seamIn: 0.25 });
for (const c of list) {
  console.log(c.piece, c.size, c.count, c.strips);
}
```

Strips are counted from the usable width after selvedges are trimmed. Order a little extra, since one slip of the rotary blade is common.

## Arranging colours

```ts
const grid = throwSize.shuffle(["sage", "rust", "cream"], { seed: 7 });
console.log(grid.render());
```

No two neighbours share a colour when three or more fabrics are given. The same seed always gives the same arrangement, so you can return to one you liked.

## Backing and binding

Backing is made larger than the top on every side, and the seam direction is chosen to use less cloth. Binding length adds spare for mitred corners and the final join.

## Out of scope

Triangles inside a block, curved piecing and hand applique are your own design work. Only the outer size of each block matters here. Quilting thread and wadding loft are not estimated.

## Metric

Pass `unit: "cm"` to work in centimetres. Seam allowance then defaults to three quarters of a centimetre, and rounding steps follow common ruler markings.

## Labels

`throwSize.labels()` numbers each block by row and column. Pin the tags on before sewing, and a floor full of squares stays in order when the cat walks through.

## Precuts

Bundles of squares and strips save time at the board. Describe what you bought and `throwSize.fromPrecut({ kind: "square", size: 5, count: 84 })` reports how many blocks it covers, how many squares are left over and what still needs buying for sashing and borders.

## Order of sewing

```ts
const plan = throwSize.assembly();
plan.forEach((step, i) => console.log(i + 1, step.join, step.press));
```

Rows are built first and then joined, with pressing directions alternating so that seams nest against each other. Following the same order on every row keeps bulk low at the corners, where four pieces of cloth would otherwise pile up under the needle.

## Links

- [Releases](https://github.com/fehoz/l/releases)
- [Wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | The suite runs in a few seconds |

## FAQ

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**How do I check a change?**
Add a test for the case you care about and run the suite.

**Which runtime does it need?**
Node 20 or later is enough.

## Contributing

Small pull requests with a test case are welcome.
