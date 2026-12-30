# Using vofos

This usage guide shows how to run vofos on TLS certificates, from a one-off hostname audit check to a step in a CI job.

```sh
python -m vofos sample.tls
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
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
