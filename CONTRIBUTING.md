# Contributing to CommitFence

Start with the [user guide](docs/usage.md) for current CLI behavior and the
[design overview](docs/design.md) for the analysis pipeline, package boundaries,
and current limitations.

## Local setup

Install Git and [mise](https://mise.jdx.dev/installing-mise.html), then run the
tests from the repository root.

```sh
mise run test
```

Mise installs the Go version pinned in [mise.toml](mise.toml), and Go downloads
dependencies as needed.

The `go` commands below assume [mise is activated in your shell](https://mise.jdx.dev/shell-setup.html).
Without activation, use [`mise run`](https://mise.jdx.dev/cli/run.html) for
project tasks and prefix individual `go` commands with [`mise exec --`](https://mise.jdx.dev/cli/exec.html).

Tests run in process and do not need a database, Oracle client, or a built
CommitFence executable.

## Make a change

Keep each change focused on one behavior or problem. Preserve the boundary
between `internal/analysis`, which returns structured reports, and `internal/cli`,
which handles arguments, configuration, rendering, and exit status.

Format Go files with `mise run fmt`. For a focused test run, pass the package
and test name to Go.

```sh
go test ./internal/analysis -run TestCheckInputs
go test ./internal/cli -run TestConfigAndCLIOverrides
```

For analysis changes, extend the existing acceptance tests around
`analysis.Check` with small real-file fixtures. Assert the observable report:
diagnostic kinds, locations, routines, evidence, and deterministic ordering.
Reuse the [fixture corpus](internal/analysis/testdata/README.md) where possible;
add a fixture for a distinct supported behavior or a regression. Keep CLI tests
focused on configuration, rendering, and status selection. Fixture tests must not
build or launch the executable.

The CLI help has one reviewed golden file. When an intentional command, flag, or
help change affects it, regenerate only that golden and inspect the diff:

```sh
go test ./internal/cli -run '^TestCommandLine$' -update
git diff -- internal/cli/testdata/commandline.golden
```

Update the user guide for user-visible changes and the design overview when
architecture or supported analysis behavior changes.

## Validate the result

Run the repository checks before submitting:

```sh
mise run check
mise run vulncheck
mise run build
git diff --check
```

Use `mise tasks` to list available tasks and
[`mise run <task>`](https://mise.jdx.dev/cli/run.html) to run one.

| Task | Purpose |
| --- | --- |
| `test` | Run the full Go test suite. |
| `lint` | Check formatting and run `go vet` and Staticcheck. |
| `test-race` | Run tests with the race detector. |
| `vulncheck` | Check dependencies for known vulnerabilities. |
| `licensecheck` | Check Go dependency licenses for all release targets. |
| `licenses <target> <dir>` | Generate `THIRD_PARTY_LICENSES.txt` for a release target, for example `mise run licenses linux_amd64 bin`. |
| `check` | Run lint, race tests, and the dependency license check. |

Staticcheck and govulncheck are declared in `go.mod`. The mise tasks run them
with `go tool`. To update one, use `go get -tool package@version` with the
package path from the `tool` directive and the chosen version. Then run
`go mod tidy` and the repository checks.

The current dependency license allowlist is Apache-2.0, BSD-3-Clause, and MIT.
Other licenses are open for discussion.

The race detector requires a supported platform and C compiler. The vulnerability
check needs network access to download its tool and query the vulnerability
database. Include any checks you could not run and the reason in your pull
request.

## Submit a pull request

Use Conventional Commit subjects, such as `fix: preserve diagnostic ordering`,
`feat: support a new source form`, or `docs: clarify transaction declarations`.
Describe the problem, the resulting behavior, and the checks you ran. Include a
small before/after example when it helps explain a behavior change, and link the
relevant issue or design decision when one exists. Keep generated artifacts and
unrelated cleanup out of the change unless they are needed for it.
