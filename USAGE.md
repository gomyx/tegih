# Using juzuw

This usage guide shows how to run juzuw on DNS records, from a one-off dnssec fix check to a step in a CI job.

```sh
npx juzuw sample.dns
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
