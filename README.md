# zetoc

zetoc: point it at your measured quantities, get a list of speed lint findings, nothing more.

zetoc - speed lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Running it

```sh
npx zetoc sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
zetoc [note] quantity #1: US customary and imperial gallons differ by about 20 percent
zetoc [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
zetoc [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
zetoc [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
zetoc [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
zetoc [pass] quantity #6: dimensionless ratios still need a stated base to compare
zetoc [note] quantity #7: US customary and imperial gallons differ by about 20 percent
zetoc [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
zetoc [pass] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
