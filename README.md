# sutab

I wrote sutab after the third time literal scan in TOML files broke a release; it is one Python file.

sutab - literal scan for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m sutab sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
sutab [note] table #1: local date-times carry no offset and are easy to misread as 
sutab [pass] table #2: dotted keys and table headers can define the same table in c
sutab [repair] table #3: integers are 64-bit, so larger values must be strings
sutab [pass] table #4: a table cannot be defined twice, even with the same keys
sutab [note] table #5: inline tables cannot span multiple lines in TOML 1.0
sutab [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
sutab [note] table #7: local date-times carry no offset and are easy to misread as 
sutab [repair] table #8: dotted keys and table headers can define the same table in c
sutab [pass] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sutab only handles literal scan for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
