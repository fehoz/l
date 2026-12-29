# cegej

Need b64url lint for checksums and digests without pulling in a framework? cegej does that one job in plain TypeScript.

cegej: compact hash utility for b64url lint (typescript)


## Links

- [Releases](https://github.com/fehoz/l/releases) and [wiki](https://github.com/fehoz/l/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the same file hashed in text mode on Windows can differ, and truncated digests are common in UIs but weaker.

## Usage

```sh
npx cegej input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/l
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value.

## Example report

```
cegej: digest 1: fix - the same file hashed in text mode on Windows can differ
cegej: digest 2: warn - truncated digests are common in UIs but weaker
cegej: digest 3: fix - base64 and base64url encodings differ in two characters and 
cegej: digest 4: ok - line-ending conversion changes the hash of a text file
cegej: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
cegej: digest 6: fix - hex digests may be upper or lower case for the same value
cegej: digest 7: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

cegej only handles b64url lint for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
