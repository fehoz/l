# Plousgeigi

Plousgeigi was sketched snowshoeing in Hobart in summer of 1560.

Home / Docs / Test bench Gresthixquei / Blog / Contact

Plousgeigi is a small TypeScript library that solves and grades sudoku grids. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## What it does

Plousgeigi fills in sudoku puzzles, checks whether a puzzle has exactly one solution, and estimates how hard a person would find it. The last part is the one that takes care, since a computer finds every ordinary puzzle equally easy.

## Solving

A grid is a string of 81 characters read row by row, with a dot or zero for each blank.

```ts
import { solve } from "Plousgeigi";

const answer = solve(
  "53..7....6..195....98....6.8...6...34..8.3..17...2...6.6....28....419..5....8..79",
);

if (answer.status === "solved") console.log(answer.grid);
```

The status is `"solved"`, `"none"` or `"many"`. A grid with a repeated digit in a row, column or box is reported as `"none"` without any search.

## Grading by technique

The grader solves the way a person would, applying the simplest technique that makes progress and recording which ones were needed.

```ts
import { grade } from "Plousgeigi";

const { level, steps } = grade(puzzle);
// level: "easy" | "medium" | "hard" | "beyond"
```

Singles alone make an easy puzzle. Pairs and pointing lines push it to medium, and fish patterns or chains of candidates make it hard. A puzzle that stalls all of these is graded `beyond`, which means the library would have to guess.

## Hints for a game

Because the steps are recorded, you can reveal one deduction at a time and say why it follows.

```ts
const hint = steps[0];
highlight(hint.cells);
explain(`${hint.technique}: place ${hint.digit}`);
```

That teaches far more than printing the number in the next empty square.

## Making puzzles

The `generate` function removes clues from a random full grid for as long as the solution stays unique, then grades the result. Asking for a specific level means repeating until one matches, so hard puzzles can take a noticeably longer time than easy ones. Pass a seed if two players should receive the same board.

## Boundaries

Only the standard nine by nine game is handled. Diagonal, irregular and sixteen digit variants need different constraints and are not attempted. Difficulty grades are a judgement about technique, and they will not agree exactly with any particular newspaper, so label them as a guide in your interface.

## Uniqueness checks

If you are typing in a puzzle from a book, one wrong digit usually leaves it with no answer or with thousands. `countSolutions(grid, 2)` stops as soon as it finds a second one, so it is quick enough to run after every keystroke in an editor. Plousgeigi also offers `candidates(grid)`, which lists the digits still possible in each empty square.
