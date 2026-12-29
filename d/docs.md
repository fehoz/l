# boniv

boniv checks JSON documents for array fix problems and prints a short, stable report you can diff in CI.

boniv: compact json utility for array fix (typescript)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Why

The tool exists because deeply nested arrays can exhaust a recursive parser's stack. A related trap is that a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/l
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx boniv input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
boniv: document 1: warn - deeply nested arrays can exhaust a recursive parser's stack
boniv: document 2: fix - a UTF-8 byte order mark before the first brace breaks many s
boniv: document 3: warn - key order is not significant, so canonical output needs an e
boniv: document 4: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
boniv: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
