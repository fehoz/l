# Tibenpai

Tibenpai is a TypeScript library that keeps a music practice diary and next steps. This is part of the Quelmarrow project.

## Overview

Players tend to rehearse whatever already sounds good. Tibenpai records short entries about each session and nudges you toward the pieces, scales and passages that have been neglected or that stalled below their target tempo.

## Logging a session

```ts
import { PracticeDiary } from "Tibenpai";

const diary = new PracticeDiary();
diary.add({ item: "D melodic minor", minutes: 8, bpm: 92, felt: "shaky" });
diary.add({ item: "Gigue, bars 17-32", minutes: 15, bpm: 60, felt: "ok" });
```

The `felt` field takes `"shaky"`, `"ok"` or `"solid"`. It is deliberately coarse, because people can answer it in a second while still holding the instrument.

## Targets

```ts
diary.target("Gigue, bars 17-32", { bpm: 104, by: "2026-06-01" });
const gap = diary.progress("Gigue, bars 17-32");
console.log(`${gap.current} of ${gap.goal} bpm, about ${gap.weeksAtThisRate} weeks to go`);
```

The rate is a straight line fitted through the last six sessions for that item. With fewer than three entries the week estimate is left undefined.

## Planning today

Tell the planner how long you have and it fills the time, putting warm-ups first and finishing on something you rated solid.

```ts
const today = diary.suggest({ minutes: 40, warmup: ["long tones"], maxItems: 4 });
today.forEach((block) => console.log(block.minutes, block.item, block.reason));
```

Each block carries a plain reason such as "not played for 12 days" or "tempo flat for three sessions", so you can overrule it with good cause.

## Storage

The diary is an ordinary object. Save it with `diary.export()` and restore it with `PracticeDiary.from()`. Nothing is written anywhere unless your program does the writing.

## Limits

No audio is analysed. The library cannot tell whether you played in tune, only what you told it. Tempo tracking assumes a steady pulse, so free-time pieces are better logged without a `bpm` value; they will still rotate into suggestions based on how long they have rested.

## Notes

Items are matched by their exact name. If you rename a piece, call `diary.rename(old, next)` to carry its history across. Totals by week are available from `diary.weekly()`, which counts Monday as the first day unless `weekStart` says otherwise.

## Lessons

Teachers can prepare a list for the week and hand it to a pupil as data. `diary.assign(items, { until: "2026-03-20" })` marks those entries so the daily suggestion favours them until the date passes. Afterwards they return to the normal rotation. The weekly total for assigned material is reported separately, which makes a lesson easier to start: both of you can see that the study got forty minutes while the scales got none, without anyone having to remember or apologise.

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
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**Are types included?**
Yes, types ship with it.

**How do I check a change?**
Add a test for the case you care about and run the suite.

## Contributing

Small pull requests with a test case are welcome.
