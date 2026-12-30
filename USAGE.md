# Using dorar

This usage guide shows how to run dorar on measured quantities, from a one-off unit scan check to a step in a CI job.

```sh
npx dorar sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
