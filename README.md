# mobir

I wrote mobir after the third time hsl score in color values broke a release; it is one Python file.

mobir - hsl score for color values, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m mobir sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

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
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
mobir [pass] color #1: alpha may be written as 0-1 or as a percentage
mobir [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
mobir [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
mobir [pass] color #4: named CSS colors differ slightly from X11 names with the sam
mobir [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
mobir [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
mobir [note] color #7: alpha may be written as 0-1 or as a percentage
mobir [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
mobir [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mobir only handles hsl score for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
