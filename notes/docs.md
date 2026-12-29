# fikar

This repository holds fikar, a dependency-free Python helper that makes host map on network identifiers predictable.

fikar: compact net utility for host map (python)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Usage

```sh
python -m fikar input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: leading zeros in dotted IPv4 are octal to some libraries, and zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/l
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value.

## Example report

```
fikar: record 1: warn - leading zeros in dotted IPv4 are octal to some libraries
fikar: record 2: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
fikar: record 3: fix - CIDR blocks with host bits set are accepted by some tools an
fikar: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
