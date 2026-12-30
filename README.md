# nubum

nubum is a TypeScript utility that inspects measured quantities for temp scan issues and returns a precise exit code.

nubum - temp scan for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nubum sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
nubum [note] quantity #1: dimensionless ratios still need a stated base to compare
nubum [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
nubum [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
nubum [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
nubum [note] quantity #5: US customary and imperial gallons differ by about 20 percent
nubum [note] quantity #6: the abbreviation m can mean metre or minute depending on con
nubum [pass] quantity #7: dimensionless ratios still need a stated base to compare
nubum [note] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
