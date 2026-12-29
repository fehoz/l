# pacel

This repository holds pacel, a dependency-free TypeScript helper that makes key scan on environment files predictable.

pacel: compact env utility for key scan (typescript)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Usage

```sh
npx pacel input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/l
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed.

## Example report

```
pacel: variable 1: fix - variable expansion like ${VAR} is loader-specific
pacel: variable 2: warn - export prefixes are accepted by some loaders and not others
pacel: variable 3: ok - multi-line values need quotes and are often mishandled
pacel: variable 4: fix - duplicate keys silently override earlier ones
pacel: variable 5: warn - .env files have no single standard for quoting or escaping
pacel: variable 6: ok - secrets end up in .env files that get committed
pacel: variable 7: ok - variable expansion like ${VAR} is loader-specific
pacel: variable 8: fix - export prefixes are accepted by some loaders and not others
pacel: variable 9: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
