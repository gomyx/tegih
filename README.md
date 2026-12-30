# mekaf

mekaf: point it at your TOML files, get a list of literal count findings, nothing more.

mekaf - literal count for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m mekaf sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys.

## Sample output

```
mekaf [repair] table #1: local date-times carry no offset and are easy to misread as 
mekaf [repair] table #2: integers are 64-bit, so larger values must be strings
mekaf [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
mekaf [repair] table #4: dotted keys and table headers can define the same table in c
mekaf [note] table #5: inline tables cannot span multiple lines in TOML 1.0
mekaf [repair] table #6: a table cannot be defined twice, even with the same keys
mekaf [pass] table #7: local date-times carry no offset and are easy to misread as 
mekaf [repair] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mekaf only handles literal count for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
