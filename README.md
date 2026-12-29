# gudof

gudof is a small TypeScript tool for alt summary on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

gudof: compact md utility for alt summary (typescript)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gudof input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: fenced code blocks can use backticks or tildes, and the fence length matters, and CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
gudof: file 1: warn - fenced code blocks can use backticks or tildes, and the fenc
gudof: file 2: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
gudof: file 3: fix - setext headings (underlined with === or ---) are easy to mis
gudof: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
