# Keiburu

Keiburu is a TypeScript library that logs car tyre pressures and tread. This is part of the Quelmarrow project.

## Four corners

Soft tyres waste fuel and wear at the edges. Keiburu stores monthly readings for each wheel and tells you which one is slowly leaking before the warning light does.

## Recording

```ts
import { TyreLog } from "Keiburu";

const log = new TyreLog({ frontBar: 2.3, rearBar: 2.1 });
log.read("2027-02-01", { fl: 2.3, fr: 2.2, rl: 2.1, rr: 1.9 }, { cold: true });
```

Targets come from the sticker inside the door or the handbook. Check pressures before driving, because warm air reads high.

## Spotting a leak

```ts
const slow = log.leaks({ barPerMonth: 0.1 });
slow.forEach((l) => console.log(l.wheel, l.rate, l.confidence));
```

A single low figure may be a clumsy gauge. A falling line across several dates is what gets flagged.

## Temperature correction

Cold snaps lower every tyre together. Supply `ambientC` with each entry and the trend is adjusted, so winter does not look like four punctures at once.

## Tread depth

```ts
log.tread("2027-02-01", { fl: [4.1, 4.4, 4.0], fr: [5.0, 5.1, 5.0] });
console.log(log.wearPattern("fl"), log.monthsLeft("fl"));
```

Three points across the width show uneven wear. A middle that wears faster suggests too much air, while both shoulders point to too little. One side alone hints at alignment.

## Units

Pounds per square inch are accepted with a `psi` suffix and converted on entry. Displayed values follow whichever you set when creating the log.

## Caution

Legal tread minimums differ between places, so set `minimumMm` yourself. This is a notebook, not an inspection. Cuts, bulges and age cracks need eyes and hands, and a garage if in doubt.

## Rotation

Swapping wheels resets positions. Tell the log with `log.rotate("front-to-back")` and each history follows its rubber instead of staying with the corner.

## The spare

The fifth wheel is forgotten until the day it is needed, often flat. Add it as `sp` with its own target, which is usually higher than the road wheels for a narrow temporary spare. A reminder field reports how many months have passed since anyone looked at it.

## Reading history

```ts
const rows = log.history("rr", { since: "2026-09-01" });
rows.forEach((r) => console.log(r.date, r.bar, r.note));
```

Notes are worth adding when you top up, fit a new valve cap or have a repair done. Months later they explain a sudden step in the figures that would otherwise look like a fault in the gauge or a mistake in typing.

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
| Runtime | Node 20 or later |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**Are types included?**
Yes, types ship with it.

**Are there any dependencies?**
No. It has no runtime dependencies.

**What is the licence?**
MIT. Commercial use is fine.

## Contributing

Please include the exact input that misbehaves.
