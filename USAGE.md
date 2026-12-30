# Using nefon

This usage guide shows how to run nefon on dates and durations, from a one-off tzdb summary check to a step in a CI job.

```sh
npx nefon sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
