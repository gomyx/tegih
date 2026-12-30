# zecux

zecux handles norway lint for YAML documents with no configuration and no third-party packages.

zecux - norway lint for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zecux sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while tabs are not allowed for indentation, only spaces.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
zecux [note] document #1: a document can hold several streams separated by ---
zecux [note] document #2: tabs are not allowed for indentation, only spaces
zecux [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
zecux [pass] document #4: anchors and aliases can expand exponentially (the billion la
zecux [pass] document #5: the Norway problem: unquoted NO, off and y become booleans u
zecux [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
zecux [repair] document #7: a document can hold several streams separated by ---
zecux [pass] document #8: tabs are not allowed for indentation, only spaces
zecux [note] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
