# Trildoudeim

Trildoudeim is a small TypeScript library that rotates household chores among roommates. This is part of the Quelmarrow project.

Its test bench is named Skaisrailtax.

## Purpose of the library

Shared flats run on goodwill until the bathroom goes unscrubbed for a month. Trildoudeim produces a rota that moves each job from person to person, balances the unpleasant ones, and copes with holidays. The output is plain data, so you can print it for the fridge door or post it to the household chat.

## Setting up

List who lives in the flat and what needs doing. Every chore has a frequency and an effort score from one to five, which you agree on together. That score is what the balancing uses, so argue about it once and then leave it alone.

```ts
import { household } from "Trildoudeim";

const home = household({
  people: ["Jo", "Sam", "Lee"],
  chores: [
    { name: "bins", every: "week", effort: 1 },
    { name: "bathroom", every: "week", effort: 4 },
    { name: "oven", every: "month", effort: 5 },
  ],
});
```

## Building a rota

Ask for any number of weeks. The planner tries to give everyone a similar total effort over the whole span, and it avoids handing the same job to the same person twice in a row. With only two residents that second rule is relaxed for monthly jobs.

```ts
const rota = home.rota({ from: "2026-03-02", weeks: 8 });
rota.week(1).forEach((a) => {
  console.log(a.person, a.chore);
});
```

## Time away

Mark absences before generating the plan, or regenerate from a given date when plans change. Jobs are shared among those present. The person who was away does not return to a mountain of catch-up work, although their tally is gently nudged so things even out over later weeks.

```ts
home.away("Sam", "2026-03-16", "2026-03-22");
const revised = home.rota({ from: "2026-03-16", weeks: 6 });
```

## Keeping score

Tick off finished jobs and the next rota takes real history into account. If somebody repeatedly skips a task, the report shows it in neutral terms: the job, the week and whether another person covered. There are no points, streaks or penalties, since those tended to start more quarrels than they settled.

```ts
home.done("bathroom", { by: "Lee", week: "2026-03-09" });
console.log(home.balance());
```

## When people move

Flats change hands, and Trildoudeim expects that. A newcomer starts with the average tally of everyone else, so they are neither saddled with old debts nor given a free month. Someone who leaves is removed from future weeks while past entries stay as they were. Regenerate the rota from the moving date and the remaining jobs settle into a new order without disturbing what was already done.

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
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**Are there any dependencies?**
No. It has no runtime dependencies.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**How do I check a change?**
Run the test suite; a change needs a passing test.

## Contributing

Small pull requests with a test case are welcome.
