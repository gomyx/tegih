# qidaz

qidaz: point it at your Dockerfiles, get a list of ignore scan findings, nothing more.

qidaz - ignore scan for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m qidaz sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
qidaz [pass] instruction #1: build arguments declared before FROM are only visible to FRO
qidaz [pass] instruction #2: a .dockerignore file controls what reaches the build context
qidaz [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
qidaz [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
qidaz [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
qidaz [note] instruction #6: the latest tag is mutable and breaks reproducible builds
qidaz [pass] instruction #7: build arguments declared before FROM are only visible to FRO
qidaz [note] instruction #8: a .dockerignore file controls what reaches the build context
qidaz [repair] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
