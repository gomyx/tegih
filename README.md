# mexag

mexag is a TypeScript utility that inspects measured quantities for angle summary issues and returns a precise exit code.

mexag - angle summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx mexag sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/tegih
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
mexag [note] quantity #1: US customary and imperial gallons differ by about 20 percent
mexag [note] quantity #2: dimensionless ratios still need a stated base to compare
mexag [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
mexag [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
mexag [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
mexag [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
mexag [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
mexag [repair] quantity #8: dimensionless ratios still need a stated base to compare
mexag [pass] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
