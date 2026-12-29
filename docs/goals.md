# Sketreifaix

Sketreifaix is a TypeScript library that keeps a family freezer inventory. Drafted rowing in Bruges in summer of 1641.

It grew out of notes taken fencing in Tromso in autumn of 1672.

## What is in there

Frosty tubs with no label become mystery dinners. Sketreifaix records what went into the freezer, which drawer holds it and how long it has been waiting, so food gets eaten while it is still pleasant.

## Putting food away

```ts
import { Freezer } from "Sketreifaix";

const chest = new Freezer({ drawers: ["top", "middle", "bottom"] });
chest.put("lentil soup", { portions: 4, drawer: "top", on: "2027-01-08" });
chest.put("sliced bread", { portions: 1, drawer: "middle" });
```

Dates default to today. Categories such as soup, fish or fruit carry their own suggested keeping time, which you are free to override.

## Using it up

```ts
const soon = chest.oldest({ limit: 3 });
for (const item of soon) {
  console.log(item.name, item.drawer, item.weeksStored);
}
```

The list is ordered by how close each entry is to its suggested limit rather than by age alone, since fish fades sooner than berries.

## Taking portions out

`chest.take("lentil soup", 2)` lowers the count and removes the entry once nothing is left. Taking more than exists is refused with a message naming the real number, which usually means somebody helped themselves without saying.

## Meal ideas by stock

```ts
const supper = chest.enough({ people: 5, category: "soup" });
supper.forEach((s) => console.log(s.name, s.portions));
```

Only items with sufficient portions for everyone at the table appear. Combine two small tubs by passing `allowMix: true`.

## Defrost day

Call `chest.emptyPlan()` before clearing the ice. It lists drawers in the order to unload them and counts how many cool bags you will want.

## Limits

Suggested keeping times concern quality, not safety. Food that has thawed and warmed should be judged by the guidance where you live. Temperatures are never measured here, and a power cut has to be noted by hand. Records export as an array through `chest.dump()`, ready to store in a file of your choosing.

## Labels

A short code is issued for every entry. Write it on the lid with a freezer pen and the tub can be found again without scraping off rime to read a long description. Codes are reused only after a year, which keeps old scraps of tape from pointing at the wrong meal.

## Batch cooking

```ts
const plan = chest.batch("bean chilli", { cooked: 10, eatNow: 4 });
console.log(plan.freeze, plan.drawer, plan.tubs);
```

After a big cook, this shares the spare helpings into tubs of the size you usually thaw and picks the drawer with the most room. Leave a finger of space below each lid, because liquids swell as they harden and can push a cover clean off. Cool the pot before anything goes in, so that neighbouring packets do not soften.

## Shopping check

Before buying frozen peas again, ask `chest.has("peas")`. The answer includes the count and the drawer, saving a chilly rummage with the door hanging open.
