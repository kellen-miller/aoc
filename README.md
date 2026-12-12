# Advent of Code (aoc)

## Description

This repository contains my solutions to the Advent of Code challenges.

## How To Run
Solutions are organized as `/<year>/<language>/...` so that each language can keep year-specific code together. Shared helpers for a language live under `languages/<language>`.

Install [mise](https://mise.jdx.dev) and run `mise install` to get the toolchain. Available flags when running via `mise run run` (for example `mise run run --year 2024 --day 1`):

- `--year` - Year of the challenge, default is `all`
- `--day` - Day of the challenge, default is `all`
- `--part` - Part of the challenge, default is `all`
- `--lang` - Language identifier, default is `all` (set with `--language`)

```bash
# Run all challenges for every language/year combination
mise run run

# Run a specific problem for Go
mise run run --year 2024 --day 1 --part 1 --language go

# Run all days/parts for Go in 2023
mise run run --year 2023 --language go
```

## Languages

- [go](languages/go/)

### Scaffolding Days

Language templates live under `templates/<language>` and are rendered with Go's `text/template`. Use the `new` task to hydrate them:

```bash
# Create 2024/day12 in Go (language defaults to go)
mise run new --year 2024 --day 12 --language go
```

When scaffolding Go days the task automatically formats the generated code and refreshes the Go runner (`go generate ./languages/go/cmd/advent`), so new days are runnable immediately.

## Go lint policy

Go CI uses the shared action's bundled formatting and lint policy. The existing
package-test selection still avoids solver tests that require local puzzle inputs.

For the same local policy, install the pinned tools with `mise install` (golangci-lint 2.15.0) and set `CI_POLICY_REPO` to an
absolute path to a `kellen-miller/ci` checkout at the workflow's reviewed revision:

```bash
CI_POLICY_REPO=/path/to/ci mise run lint
# or: mise run lint --policy /path/to/ci
```

This checks formatting and lint without rewriting files. The separate copied Go
lint configuration is removed.
