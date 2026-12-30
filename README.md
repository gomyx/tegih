# cunak

cunak handles yanked trace for version strings with no configuration and no third-party packages.

cunak - yanked trace for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cunak sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version.

## Sample output

```
cunak [note] version #1: a leading v is common in tags but not part of the semver gra
cunak [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
cunak [pass] version #3: build metadata after + is ignored for precedence
cunak [pass] version #4: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cunak only handles yanked trace for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest version that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
