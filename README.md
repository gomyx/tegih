# ceqog

ceqog handles bump trace for version strings with no configuration and no third-party packages.

ceqog - bump trace for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while leading zeros in numeric fields are invalid.

## Running it

```sh
npx ceqog sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
ceqog [note] version #1: a leading v is common in tags but not part of the semver gra
ceqog [note] version #2: leading zeros in numeric fields are invalid
ceqog [repair] version #3: build metadata after + is ignored for precedence
ceqog [repair] version #4: pre-release versions sort before the release with the same c
ceqog [pass] version #5: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

ceqog only handles bump trace for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest version that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
