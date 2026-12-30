# tahif

tahif is a TypeScript utility that inspects measured quantities for dim report issues and returns a precise exit code.

tahif - dim report for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tahif sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
tahif [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
tahif [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
tahif [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
tahif [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
tahif [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
tahif [pass] quantity #6: dimensionless ratios still need a stated base to compare
tahif [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
tahif [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
tahif [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
