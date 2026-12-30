# kuvof

kuvof: point it at your version strings, get a list of compat guard findings, nothing more.

kuvof - compat guard for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx kuvof sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
kuvof [note] version #1: a leading v is common in tags but not part of the semver gra
kuvof [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
kuvof [note] version #3: leading zeros in numeric fields are invalid
kuvof [repair] version #4: pre-release versions sort before the release with the same c
kuvof [note] version #5: numeric pre-release identifiers compare numerically, others 
kuvof [repair] version #6: build metadata after + is ignored for precedence
kuvof [note] version #7: a leading v is common in tags but not part of the semver gra
kuvof [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
kuvof [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kuvof only handles compat guard for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
