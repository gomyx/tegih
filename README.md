# pitus

pitus is a Python utility that inspects geographic coordinates for precision trace issues and returns a precise exit code.

pitus - precision trace for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pitus sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, distance on a sphere is not Euclidean; haversine is the usual approximation.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
pitus [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
pitus [repair] point #2: distance on a sphere is not Euclidean; haversine is the usua
pitus [pass] point #3: ring winding order matters in GeoJSON RFC 7946
pitus [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
pitus [note] point #5: degrees-minutes-seconds strings use several symbol conventio
pitus [note] point #6: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
