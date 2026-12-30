# qeviq

qeviq handles peer audit for version strings with no configuration and no third-party packages.

qeviq - peer audit for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qeviq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, leading zeros in numeric fields are invalid.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
qeviq [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
qeviq [note] version #2: leading zeros in numeric fields are invalid
qeviq [repair] version #3: numeric pre-release identifiers compare numerically, others 
qeviq [repair] version #4: pre-release versions sort before the release with the same c
qeviq [note] version #5: a leading v is common in tags but not part of the semver gra
qeviq [note] version #6: build metadata after + is ignored for precedence
qeviq [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
qeviq [pass] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qeviq only handles peer audit for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
