# rivec

rivec checks environment files for secret score problems and prints a short, stable report you can diff in CI.

rivec: compact env utility for secret score (typescript)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/l
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx rivec input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others.

## Example report

```
rivec: variable 1: warn - secrets end up in .env files that get committed
rivec: variable 2: warn - duplicate keys silently override earlier ones
rivec: variable 3: ok - variable expansion like ${VAR} is loader-specific
rivec: variable 4: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
