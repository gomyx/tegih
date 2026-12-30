# Using sesol

This usage guide shows how to run sesol on DNS records, from a one-off fqdn summary check to a step in a CI job.

```sh
npx sesol sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
