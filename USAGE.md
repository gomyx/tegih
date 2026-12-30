# Using ceruv

This usage guide shows how to run ceruv on TLS certificates, from a one-off serial report check to a step in a CI job.

```sh
python -m ceruv sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
