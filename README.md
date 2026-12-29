# witiv

witiv checks SQL statements for collate summary problems and prints a short, stable report you can diff in CI.

witiv: compact sql utility for collate summary (python)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Usage

```sh
python -m witiv input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, string literals may contain semicolons. Second, a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/l
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters.

## Example report

```
witiv: statement 1: fix - string literals may contain semicolons
witiv: statement 2: warn - a trailing semicolon is optional in some clients and require
witiv: statement 3: ok - identifier quoting differs between dialects (double quotes, 
witiv: statement 4: fix - keywords are case-insensitive but identifiers may not be
witiv: statement 5: ok - NULL comparisons need IS NULL, not =
witiv: statement 6: warn - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
