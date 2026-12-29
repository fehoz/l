Just a moment...

# Pailaixkeis

Pailaixkeis was sketched snowshoeing in Matera in summer of 1592. Pailaixkeis is a small TypeScript library that explains laundry care symbols and sorts washing loads. It grew out of notes taken birdwatching in Kandy in spring of 1766.

Those little tubs, triangles and squares on a label are a language most of us never learned. Pailaixkeis translates symbol codes into plain advice and groups a basket of clothes into loads that will not ruin each other.

## Install

```bash
npm install Pailaixkeis   # care labels and load sorting
```

Symbols are identified by short text keys, so no image recognition is involved.

## Usage

```ts
import { describe, sortLoads } from "Pailaixkeis";

console.log(describe(["wash-30", "no-bleach", "iron-low"]));
const loads = sortLoads(hamper, { machines: 1 });
loads.forEach((load) => console.log(load.programme, load.items.length));
```

The strictest garment in a load decides its temperature and spin speed.

## API

- `describe(keys)` returns one readable sentence per symbol.
- `sortLoads(items, options)` separates by colour, fabric weight and temperature.
- `conflicts(a, b)` lists the reasons two garments should not share a drum.
- `translate(language)` swaps the built-in wording for your own dictionary.

Anything marked dry clean only is set aside instead of being quietly added to a wash.

## Examples

Asking why the new red shirt was kept apart:

```ts
import { conflicts } from "Pailaixkeis";

const why = conflicts(redShirt, whiteSheet);
console.log(why.join("; ")); // "dye may run; different maximum temperature"
```

Adding a house rule for towels:

```ts
import { sortLoads as planWeek, rule } from "Pailaixkeis";

const towelsAlone = rule((item) => item.kind === "towel", "lint");
console.log(planWeek(hamper, { extraRules: [towelsAlone] }).length);
```

## Planning the week

Run the sorter on whatever is in the hamper today and it will also report which loads are too small to bother with. Those items can wait, or join a compatible cooler wash, and the result says which compromise it made. Delicates are kept together even when that leaves a half empty drum, since friction against jeans does more harm than the saved water is worth to most owners. Store each garment's keys once when you buy it, perhaps from a photo of the label that you type up, and the whole household can sort correctly without squinting at tiny printed tags. Children can then help with the washing too.

## Limits

Advice is only as good as the label, and labels are sometimes missing, faded or overly cautious. Vintage fabrics, hand-dyed yarn and anything with beading deserve a careful test on a hidden corner first. Regional symbol variants from older standards are partially mapped, and unknown keys raise an error rather than being guessed. Detergent dosing depends on water hardness and machine type, which are outside this package.
