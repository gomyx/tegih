# jutop

I wrote jutop after the third time fragment diff in URLs broke a release; it is one Python file.

jutop - fragment diff for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m jutop sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
jutop [pass] URL #1: query parameter order is not significant to most servers but
jutop [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jutop [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
jutop [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
jutop [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
jutop [pass] URL #6: internationalized domain names are compared in punycode form
jutop [note] URL #7: query parameter order is not significant to most servers but
jutop [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jutop [note] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jutop only handles fragment diff for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
