# sogoz

sogoz grew out of a script I kept copying between projects to handle crc summary in checksums and digests.

sogoz: compact hash utility for crc summary (typescript)


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Usage

```sh
npx sogoz input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:gomyx/tegih
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ.

## Example report

```
sogoz: digest 1: warn - base64 and base64url encodings differ in two characters and 
sogoz: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
sogoz: digest 3: ok - truncated digests are common in UIs but weaker
sogoz: digest 4: warn - hex digests may be upper or lower case for the same value
sogoz: digest 5: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

sogoz only handles crc summary for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
