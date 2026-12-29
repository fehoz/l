# Broundreibou

Broundreibou was sketched haggling in Trondheim in spring of 1875. ![Its test bench is named Quosbaispein.](pic.png) Broundreibou is a small TypeScript library that tracks rows and repeats in knitting patterns. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## About

Anyone who has lost their place in a lace chart knows the cost of an unreliable tally. Broundreibou models a pattern as sections and repeats, then tells you which row of which repeat you are on from a single running count.

## Install

```sh
npm install Broundreibou
```

## Writing a pattern

Sections are listed in knitting order. A repeat has a number of rows and either a fixed count or an open one that continues until you reach a measured length.

```ts
import { pattern } from "Broundreibou";

const scarf = pattern([
  { name: "border", rows: 6 },
  { name: "lace", rows: 12, repeat: 14 },
  { name: "border", rows: 6 },
]);
console.log(scarf.locate(47));
```

## Keeping your place

A tracker holds the current row and allows you to step back after ripping out work. Every change is kept in a short history, so an accidental tap is easy to undo. Lifelines mark rows you can safely unravel to.

```ts
const tracker = scarf.start();
tracker.next();
tracker.lifeline();
tracker.back(3);
console.log(tracker.current(), tracker.lastLifeline());
```

## Shaping reminders

Increases and decreases often happen on their own schedule, such as every eighth row. Reminders are independent of repeats and fire whenever the arithmetic lines up.

```ts
tracker.every(8, "decrease one stitch each side", { times: 6 });
```

## Right and wrong sides

Flat knitting alternates sides, and many charts show only right side rows. Broundreibou reports the side for any row and can skip plain wrong side rows in its display while still counting them. For work in the round, set `inRound` and every row is treated as facing you.

## Saving progress

The tracker serialises to a small object that you can store wherever your app keeps settings. Reloading restores the row, the lifelines and the pending reminders exactly. The library has no timer and no sound, leaving those to the interface built on top of it.

## Caveats

Gauge changes are outside its scope. If your row height differs from the designer's, use the open repeat and measure the piece instead of trusting a count.

## Charts and written rows

Some knitters follow a grid and others prefer words. You can attach either to a section, as an array of symbol strings or an array of sentences, and `locate` returns the matching line together with the row number. Symbol meanings are yours to define, since designers do not agree on them. A mismatch between the number of chart lines and the declared row count raises an error when the pattern is built, which is much kinder than finding out in the middle of the ninth repeat with a full needle of fine yarn.
