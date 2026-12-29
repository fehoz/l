# gazah

gazah grew out of a script I kept copying between projects to handle dup stats in environment files.

gazah: compact env utility for dup stats (typescript)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gazah input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |

## Why

Two details cause most bugs here. First, secrets end up in .env files that get committed. Second, variable expansion like ${VAR} is loader-specific.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping.

## Example report

```
gazah: variable 1: warn - secrets end up in .env files that get committed
gazah: variable 2: fix - variable expansion like ${VAR} is loader-specific
gazah: variable 3: warn - multi-line values need quotes and are often mishandled
gazah: variable 4: warn - export prefixes are accepted by some loaders and not others
gazah: variable 5: warn - duplicate keys silently override earlier ones
gazah: variable 6: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
