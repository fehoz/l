# nimag

nimag checks text strings for tab scan problems and prints a short, stable report you can diff in CI.

nimag: compact text utility for tab scan (python)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/l
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m nimag input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, case folding is not the same as lowercasing for some scripts.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
nimag: string 1: warn - a similarity ratio needs a stated denominator to be comparab
nimag: string 2: warn - case folding is not the same as lowercasing for some scripts
nimag: string 3: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
nimag: string 4: fix - the longest common subsequence is quadratic in time without 
nimag: string 5: fix - whitespace includes more than space and tab in Unicode
nimag: string 6: ok - grapheme clusters, not code points, are what users see as ch
nimag: string 7: warn - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
