# Daimquaga

Daimquaga is a TypeScript library that logs aquarium water tests and bad readings. This is part of the Quelmarrow project.

## Purpose

New tanks go through a cycle where ammonia rises, then nitrite, then nitrate. Daimquaga stores the results from a home test kit, compares them with the ranges suited to your stock, and tells you when a water change is due and roughly how large it should be.

## Recording a test

```ts
import { Tank } from "Daimquaga";

const tank = new Tank({ litres: 120, stock: "tropical-community" });
tank.test({ on: "2026-01-05", ammonia: 0.5, nitrite: 0.0, nitrate: 20, ph: 7.2 });
```

Concentrations are in milligrams per litre, matching the colour charts in most kits. Leave out anything you did not measure.

## Warnings

```ts
const status = tank.status();
for (const alert of status.alerts) console.log(alert.level, alert.what, alert.advice);
if (status.cycling) console.log("still cycling, add no fish yet");
```

Levels are `"watch"` and `"act"`. The second is reserved for readings that can harm fish within a day or two.

## Water changes

Dilution is predictable: replacing a quarter of the water removes a quarter of the dissolved waste, provided the tap water contains none. Enter your tap readings and the estimate accounts for them.

```ts
tank.tapWater({ nitrate: 12, ph: 7.6 });
const change = tank.changeNeeded({ parameter: "nitrate", target: 25 });
console.log(change.litres, change.percent, change.repeatAfterDays);
```

If the goal cannot be reached because the tap supply is already above it, the result says `unreachable` and suggests no volume.

## Trends

`tank.trend("nitrate", { days: 30 })` returns points and a slope per week. A rising slope after a steady month often points to overfeeding or a clogged filter.

## Limits

Ranges are general guidance for common stocking types, not a diagnosis. Particular species want particular conditions, and you can override any band with `tank.range(name, low, high)`. Salt water setups need extra measurements such as alkalinity, which are accepted and charted but not judged.

## Storage

Everything is held in memory until you call `tank.dump()`. The string it returns is compact JSON, and `Tank.load()` reverses it. Keep one string per tank if you run a quarantine box alongside the main one.

## Stocking changes

Adding fish raises the load on the filter. Call `tank.added({ count: 4, adultCm: 3, on })` and the library tightens its advice for the following fortnight, asking for more frequent readings while bacteria catch up. It also keeps a rough tally of adult body length against volume and mentions when the tank is getting crowded. That tally is a crude measure, since a deep bodied fish produces far more waste than a slender one of equal length.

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
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Are types included?**
Yes, types ship with it.

**Are there any dependencies?**
No. It has no runtime dependencies.

## Contributing

Small pull requests with a test case are welcome.
