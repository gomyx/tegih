# bejer

bejer: point it at your Dockerfiles, get a list of workdir map findings, nothing more.

bejer - workdir map for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m bejer sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
bejer [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
bejer [pass] instruction #2: a .dockerignore file controls what reaches the build context
bejer [note] instruction #3: build arguments declared before FROM are only visible to FRO
bejer [note] instruction #4: the latest tag is mutable and breaks reproducible builds
bejer [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bejer only handles workdir map for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest instruction that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
