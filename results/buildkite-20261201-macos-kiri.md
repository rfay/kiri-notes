# DDEV's test suite on Kiri 0.3.0 in Buildkite (2026-12-01)

The `macos-kiri` Buildkite pipeline runs DDEV's tests on Kiri on the macOS
testbots. It runs `.buildkite/macos-kiri.yml` from
[ddev/ddev#9167](https://github.com/ddev/ddev/pull/9167).

## Setup

- Pipeline: [buildkite.com/ddev/macos-kiri](https://buildkite.com/ddev/macos-kiri),
  created 2026-11-30. It builds pushes to `main` only; "Build pull requests"
  is off. Start a PR build by hand (see [lessons-learned](../docs/lessons-learned.md#buildkite-testbots)).
- Testbots: `tb-macos-arm64-5`, `-6` and `-7`, each with Homebrew Kiri 0.3.0
  opened once over Screen Sharing, `kiri domains set --http 38080 --https 38443`,
  and the agent tag `kiri=true`. The other providers on these bots
  (OrbStack, Colima, Lima, Podman, socktainer, Rancher Desktop) still run
  their own jobs there.
- The job selects Kiri with `DOCKER_CONTEXT=kiri` and runs with
  `GOTEST_SHORT`, so the integration tests use one test site.

## Results

| Build | Commit on #9167 | Result |
|---|---|---|
| [1](https://buildkite.com/ddev/macos-kiri/builds/1) | "add Kiri Buildkite and perf legs" | Canceled when build 3 started. `kiri` wasn't on the job's `PATH`, so `kiri version=` was empty |
| [3](https://buildkite.com/ddev/macos-kiri/builds/3) | "put ~/.kiri/bin on PATH" | 64 minutes on `tb-macos-arm64-5`. Kiri started and its domain ports were set by the job. 3 failures, all problem 8 (below) |
| [4](https://buildkite.com/ddev/macos-kiri/builds/4) | "accept Kiri's in-band start errors" | Queued 2026-12-01, waiting for a testbot |

Build 3 by package:

| Package | Tests | Skipped | Failed |
|---|---|---|---|
| short packages (`pkg/dockerutil`, `pkg/util`, …) | 684 | 14 | 1: `TestRunSimpleContainer` |
| `pkg/ddevapp` | 523 | 38 | 0 |
| `cmd/ddev/cmd` | 417 | 44 | 2: `TestCmdExecTerminalChild/daemon_error` and its parent |

Both failing tests expect Docker's behavior for a process that can't start.
Kiri starts the container or exec, writes `kiri: cannot start container: …`
to its stderr, and exits 127; Docker returns an API error. Reported as
[libracoder/kiri#1121](https://github.com/libracoder/kiri/issues/1121)
([draft](../issues/05-start-errors.md)). #9167 makes both tests accept Kiri's
behavior; build 4 is the first run of that.
