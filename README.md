# vigug

vigug handles addr score for email addresses and headers with no configuration and no third-party packages.

vigug - addr score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Running it

```sh
python -m vigug sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
vigug [repair] address #1: the local part is case-sensitive by spec but almost never in
vigug [note] address #2: internationalized addresses need SMTPUTF8 support end to end
vigug [note] address #3: header lines must be folded under 998 characters
vigug [pass] address #4: plus addressing (user+tag) is supported by many providers bu
vigug [repair] address #5: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vigug only handles addr score for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
