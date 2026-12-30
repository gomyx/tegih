# wijim

wijim handles workdir diff for Dockerfiles with no configuration and no third-party packages.

wijim - workdir diff for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/tegih/releases) and [wiki](https://github.com/gomyx/tegih/wiki)

## Motivation

The short version: a .dockerignore file controls what reaches the build context. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m wijim sample.docker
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
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/tegih
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
wijim [note] instruction #1: a .dockerignore file controls what reaches the build context
wijim [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
wijim [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
wijim [pass] instruction #4: build arguments declared before FROM are only visible to FRO
wijim [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
wijim [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
wijim [pass] instruction #7: a .dockerignore file controls what reaches the build context
wijim [note] instruction #8: the latest tag is mutable and breaks reproducible builds
wijim [pass] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wijim only handles workdir diff for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
