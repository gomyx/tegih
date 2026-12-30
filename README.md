# cimig

cimig handles route guard for geographic coordinates with no configuration and no third-party packages.

cimig - route guard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cimig sample.geo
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
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling.

## Sample output

```
cimig [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
cimig [note] point #2: WGS84 and web mercator coordinates look alike but are not in
cimig [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
cimig [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
cimig [note] point #5: ring winding order matters in GeoJSON RFC 7946
cimig [note] point #6: polygons that cross the antimeridian need special handling
cimig [note] point #7: degrees-minutes-seconds strings use several symbol conventio
cimig [note] point #8: WGS84 and web mercator coordinates look alike but are not in
cimig [repair] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
