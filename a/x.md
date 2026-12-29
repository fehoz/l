# Norunnou

Norunnou is a TypeScript library that formats and parses human friendly time durations. This is part of the Quelmarrow project.

## Overview

Interfaces read better with "3 days, 4 hours" than with a count of seconds, and settings files read better with `90m` than with 5400000. Norunnou goes both ways and keeps the rounding behaviour predictable.

## Formatting

```ts
import { format } from "Norunnou";

format(273_600_000);                        // "3 days, 4 hours"
format(5_425_000, { style: "short" });      // "1h 30m"
format(5_425_000, { style: "clock" });      // "1:30:25"
```

By default two units are shown, from the largest non-zero one. Set `units` to show more or fewer.

## Parsing

```ts
import { parse } from "Norunnou";
const timeout = parse("1h 15m 30s");
const loose = parse("2 weeks and 3 days");
console.log(timeout, loose);
```

Results are milliseconds. A bare number is rejected, because guessing between seconds and minutes causes real mistakes.

## Rounding

```ts
format(3_599_000, { units: 1 });                      // "59 minutes"
format(3_599_000, { units: 1, round: "nearest" });    // "1 hour"
```

The default truncates, which suits countdowns where you must not claim more time than remains. Nearest rounding carries into the next unit cleanly and never prints "60 minutes".

## Calendar units

Months and years have no fixed length, so they are not produced. If you need "2 months ago", compare two dates with your date library instead; this one only deals in exact spans.

## Words and locales

Pass a `words` table to translate unit names, giving singular and plural forms. Languages with more than two plural forms can supply a function that receives the count. Negative values are prefixed with a minus sign, or with your own `past` phrase.

## Limits

Precision is one millisecond. Spans longer than about a hundred thousand years exceed safe integer arithmetic and throw. Parsing is deliberately forgiving about spacing and commas but strict about unknown words, reporting the first one it could not read.

## Countdown display

`countdown(target, { every: 1000 })` yields formatted strings until the moment arrives, then finishes. It corrects for timer drift by reading the clock on each step instead of counting ticks, so a laptop that slept for an hour wakes with the right figure. Call `stop()` when the screen showing it goes away.

Sorting helpers are included for lists of mixed strings. `compare("2h", "90m")` returns a positive number, so passing it to an array sort orders tasks by length without converting them first.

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
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT |
| Tests | Each bug fix comes with a test |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**Are there any dependencies?**
No, installing it adds only this package.

**Which runtime does it need?**
Node 20 or later is enough.

## Contributing

Please include the exact input that misbehaves.
