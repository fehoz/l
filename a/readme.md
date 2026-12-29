# goduc

goduc grew out of a script I kept copying between projects to handle err fix in log files.

goduc: compact log utility for err fix (python)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Why

The tool exists because multi-line stack traces break line-oriented tools. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Usage

```sh
python -m goduc input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/l
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written.

## Example report

```
goduc: line 1: warn - multi-line stack traces break line-oriented tools
goduc: line 2: fix - timestamps come in several formats in the same file once ser
goduc: line 3: warn - log rotation can split one event across two files
goduc: line 4: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
goduc: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
goduc: line 6: warn - time zones are often implied rather than written
goduc: line 7: warn - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

goduc only handles err fix for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
