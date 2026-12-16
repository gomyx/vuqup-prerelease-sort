# Using vuqup-prerelease-sort

This usage guide shows how to run vuqup-prerelease-sort on version strings, from a one-off prerelease sort check to a step in a CI job.

```sh
npx vuqup-prerelease-sort sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
