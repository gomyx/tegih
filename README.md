# zasil

zasil is a Python utility that inspects color values for gray trace issues and returns a precise exit code.

zasil - gray trace for color values, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m zasil sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
zasil [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
zasil [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
zasil [pass] color #3: named CSS colors differ slightly from X11 names with the sam
zasil [repair] color #4: alpha may be written as 0-1 or as a percentage
zasil [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
zasil [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
zasil [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
zasil [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zasil only handles gray trace for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
