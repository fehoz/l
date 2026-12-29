# Pimzumroskex

Pimzumroskex is a TypeScript library that tracks savings goals and monthly deposits. This is part of the Quelmarrow project.

## Overview

A holiday next summer and a new boiler someday compete for the same spare cash. Pimzumroskex shows when each goal will be reached at the current rate, and what you would need to put aside to hit a date.

## Defining goals

```ts
import { planner } from "Pimzumroskex";

const money = planner({ monthly: 30000 });
money.goal("holiday", { target: 140000, by: "2027-06", priority: 1 });
money.goal("boiler", { target: 280000, priority: 2 });
```

Values are in minor units. The monthly figure is the pot shared among all goals.

## The forecast

```ts
const outlook = money.project({ from: "2026-07" });
for (const goal of outlook) console.log(goal.name, goal.reachedIn, goal.monthlyNeeded, goal.onTrack);
```

Dated goals take what they need first, in priority order. Whatever remains flows to the open-ended ones.

## Interest

If the money sits somewhere that pays interest, include an annual rate. It is compounded monthly and applied to each goal's own balance.

```ts
money.deposit("holiday", 25000, "2026-07");
const withRate = money.project({ from: "2026-08", annualRate: 0.031 });
console.log(withRate.find((g) => g.name === "boiler")?.reachedIn);
```

## Missed months

Life happens. `money.skip("2026-12")` removes a month from the plan, and the forecast moves out accordingly. Dated goals show the raised amount needed to recover.

## Shortfalls

When the pot cannot cover every dated goal, the lower priorities are marked `onTrack: false` with a `shortBy` value. Nothing is redistributed behind your back.

## Limits

This is arithmetic, not financial advice. Tax on interest, inflation and fees are ignored, so long horizons will look somewhat kinder than reality. Rates are assumed constant over the whole projection, although you may run it again with a lower figure to see a cautious case.

## Keeping it

`money.statement("boiler")` lists deposits and interest in date order. Export the planner with `money.toJSON()` and keep the file somewhere private, since it reveals a fair amount about your finances.

## Changing your mind

Goals move. `money.retarget("holiday", 160000)` keeps the savings already made and recalculates the months remaining. Cancelling a goal with `money.drop("boiler")` returns its balance to the shared pot, where it counts toward the next one in priority order. Each change is dated in the statement so that a sudden jump has a visible cause.

Amounts set aside for one goal are never borrowed by another unless you ask for it with a `move` call.

## Links

- [Releases](https://github.com/fehoz/l/releases)
- [Wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

## Requirements

| Item | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | Run them before sending a change |

## FAQ

**Are types included?**
Yes. Public functions are typed.

**Are there any dependencies?**
No. It has no runtime dependencies.

**What do I need to run it?**
Node 20 or later is enough.

## Contributing

Small pull requests with a test case are welcome.
