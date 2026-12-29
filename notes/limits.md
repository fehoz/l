# Queirveskou

Queirveskou is a TypeScript library that schedules flashcard reviews at spaced intervals. This is part of the Quelmarrow project.

## How it works

Cards you know well should come back rarely and cards you keep missing should come back soon. Queirveskou implements that with a small set of boxes, each with its own waiting period, which is easy to explain to a learner and easy to inspect when something looks wrong.

## Making a deck

```ts
import { deck } from "Queirveskou";

const capitals = deck<{ front: string; back: string }>({ intervals: [1, 3, 7, 16, 35] });
capitals.add("fr", { front: "France", back: "Paris" });
capitals.add("pe", { front: "Peru", back: "Lima" });
```

Intervals are in days. The card type is generic, so images or audio file names fit just as well as text.

## Reviewing

```ts
const queue = capitals.due({ today: "2026-10-01", limit: 20 });
for (const card of queue) {
  const correct = await ask(card.data.front, card.data.back);
  capitals.answer(card.id, correct ? "right" : "wrong", "2026-10-01"); }
```

A right answer moves the card up one box. A wrong one sends it back to the first. The third grade, `"hard"`, keeps it where it is.

## Looking ahead

Nothing discourages a learner like two hundred cards on one morning. The forecast shows the load in advance.

```ts
const coming = capitals.forecast({ from: "2026-10-02", days: 14 });
console.log(Math.max(...coming.map((day) => day.count)));
capitals.spread({ maxPerDay: 30 });
```

`spread` delays the best-known cards first, since a few extra days costs them least.

## Leeches

A card failed six times is usually badly written. `capitals.leeches()` lists them so you can split the question or add a memory aid.

## Limits

This is a box system, not a fitted model of forgetting. It does not learn your personal rates and makes no promise about retention percentages. Dates are whole days, so reviewing twice in one afternoon moves a card only once; the second answer is recorded in the history but leaves the box alone.

## Persistence

`capitals.snapshot()` returns plain data containing boxes, due dates and history. Store it anywhere and pass it back as the `restore` option. The snapshot records its own layout number, and older layouts are upgraded as they load.

## Writing good cards

The scheduler cannot rescue a vague question. `capitals.lint()` points out cards whose front text appears twice with different answers, backs longer than two hundred characters and fronts that contain their own answer. Each finding names the card id. None of them blocks a review, and you may silence a rule with `ignore`. Short cards with one fact each tend to climb the boxes steadily, while a card asking for a list of seven items rarely leaves the first.

## Links

- [Releases](https://github.com/fehoz/l/releases)
- [Wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Type definitions ship with the package |
| Licence | MIT |
| Tests | Each bug fix comes with a test |

## FAQ

**Does it pull in other packages?**
No, installing it adds only this package.

**Are types included?**
Yes, types ship with it.

**How is it tested?**
Add a test for the case you care about and run the suite.

## Contributing

Small pull requests with a test case are welcome.
