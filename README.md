# vutum

vutum: point it at your color values, get a list of colorblind map findings, nothing more.

vutum - colorblind map for color values, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m vutum sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
vutum [pass] color #1: named CSS colors differ slightly from X11 names with the sam
vutum [repair] color #2: alpha may be written as 0-1 or as a percentage
vutum [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
vutum [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
vutum [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
vutum [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vutum only handles colorblind map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
