# vuqup-prerelease-sort

vuqup-prerelease-sort handles prerelease sort for version strings with no configuration and no third-party packages.

vuqup-prerelease-sort - prerelease sort for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about prerelease sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/vuqup-prerelease-sort/releases) and [wiki](https://github.com/gomyx/vuqup-prerelease-sort/wiki)

## Running it

```sh
npx vuqup-prerelease-sort sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/vuqup-prerelease-sort
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
vuqup-prerelease-sort [pass] version #1: a leading v is common in tags but not part of the semver gra
vuqup-prerelease-sort [note] version #2: pre-release versions sort before the release with the same c
vuqup-prerelease-sort [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
vuqup-prerelease-sort [note] version #4: numeric pre-release identifiers compare numerically, others 
vuqup-prerelease-sort [note] version #5: build metadata after + is ignored for precedence
vuqup-prerelease-sort [note] version #6: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
