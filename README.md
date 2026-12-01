# Kiri as a Docker provider for DDEV

Notes from evaluating [Kiri](https://github.com/libracoder/kiri) as a Docker
provider for [DDEV](https://github.com/ddev/ddev).

Kiri is a small container runtime written in Rust. It serves the Docker
Engine API without dockerd, containerd or runc, so the `docker` CLI, Compose
and buildx work against it. On macOS and Windows it runs one small Linux VM.
On Linux it starts containers directly on the host kernel. It installs a
`kiri` docker context. Kiri reports `OperatingSystem: Kiri`. DDEV treats it as
generic Docker; [ddev/ddev#9167](https://github.com/ddev/ddev/pull/9167) adds
detection (`docker-platform kiri`).

## Status (2026-12-01)

**Kiri 0.3.0 fixes every problem that stopped DDEV**, so DDEV works on it with
its default settings, including router ports 80/443 on a Mac.

DDEV's test suite now runs on Kiri in Buildkite (`macos-kiri`, on
`tb-macos-arm64-5`, `-6` and `-7`). The first full run passed everything
except two tests that hit problem 8, now
[libracoder/kiri#1121](https://github.com/libracoder/kiri/issues/1121); #9167
adjusts those tests ([results](results/buildkite-20261201-macos-kiri.md)).

| Platform | Kiri | Result |
|---|---|---|
| macOS arm64 testbots, Buildkite `macos-kiri`, DDEV #9167 | 0.3.0 | DDEV's test suite (`GOTEST_SHORT`): `pkg/ddevapp` 523 tests, no failures; 3 failures elsewhere, all problem 8 ([results](results/buildkite-20261201-macos-kiri.md)) |
| macOS arm64, **Homebrew Kiri 0.3.0**, DDEV #9167 at 358b336 (main plus Kiri detection) | 0.3.0 | **Works with the default router ports 80/443**: 18/18, two projects at once, router updated in place, each project reaches its own `db`, `mysql:8.4` starts ([results](results/macos-20261129-arm64-kiri-0.3.0.md)) |
| Linux, Kiri engine nested in a privileged container on a user-namespaced Docker (a Coder workspace) | 0.2.2 / main d80976c **with 3 patches** | One project works: 17 of 18 smoke checks pass, and the one failure comes from the nesting (see [docs/linux-nested-setup.md](docs/linux-nested-setup.md)). A **second** project fails to start while the router runs (problem 5) unless DDEV has the workaround branch |
| Same, Kiri **without** the ownership fix, DDEV from [`rfay/ddev:20261120_rfay_kiri_ca_copyuidgid`](https://github.com/rfay/ddev/compare/main...rfay:ddev:20261120_rfay_kiri_ca_copyuidgid) | d80976c with only the user-namespace patches | Two projects at once, 17 of 18 checks each (same nesting-only failure) |
| Linux, Kiri installed normally (`.deb`, systemd) | not tried | expected to need only the ownership fix (#595) |
| macOS arm64, Kiri 0.2.2 run with `kiri daemon`, released DDEV v1.25.5 | 0.2.2 | One project at a time works, 18/18 ([results](results/macos-20261120-arm64.md)). v1.25.5 doesn't copy the CA, so #594 doesn't bite |
| macOS arm64, **Homebrew Kiri 0.2.2** (app opened normally), DDEV [#9167](https://github.com/ddev/ddev/pull/9167) | 0.2.2 | **Works with router ports 8080/8443**: 18/18, two projects at once. DDEV's test suites run, with Kiri-caused failures listed below ([results](results/macos-20261122-arm64-brew.md)). DDEV main without #9167 fails with the CA error |
| Windows / WSL2 | not tried | |

The rows below 0.3.0 are history. With Kiri 0.2.2 and DDEV main (after
v1.25.5), `ddev start` failed on every platform with
`ERROR: failed to read the CA key: open /usr/local/lib/ddev/mkcert/rootCA-key.pem: permission denied`,
and a second project couldn't start while another ran. #9167 worked around
both until 0.3.0; those workarounds are gone now
([docs/ddev-side-notes.md](docs/ddev-side-notes.md)). Details are in
[docs/kiri-fixes.md](docs/kiri-fixes.md).

## What had to be fixed in Kiri

| | Problem | Affects | Upstream | Fix |
|---|---|---|---|---|
| 1 | `PUT /containers/{id}/archive` (docker cp) makes root the owner of every file; Docker keeps the tar's uid/gid | **everyone**: DDEV's mkcert CA copy | [libracoder/kiri#594](https://github.com/libracoder/kiri/issues/594) | **fixed in 0.3.0** by #772 (carries #595, with Docker's `copyUIDGID` behavior) |
| 2 | `mknod` of `/dev/null` etc. refused in a user namespace; no bind-mount fallback | engine running nested or in a user namespace | [libracoder/kiri#597](https://github.com/libracoder/kiri/issues/597) | prototype branch [`rfay:20261119_rfay_userns_devices`](https://github.com/rfay/kiri/compare/main...rfay:kiri:20261119_rfay_userns_devices) |
| 3 | Default `nofile` of 1048576 above the engine's hard limit | same as 2 | #597 | same branch |
| 4 | ~~Restarting the engine container fails with `VM did not boot: File exists`~~ | was the test setup (no tmpfs on `/run`), not Kiri | none needed | `--tmpfs /run` in `run-kiri-engine.sh` |
| 5 | `POST /networks/{id}/disconnect` refused (409) for a running container's first network; Docker allows it | **everyone running more than one DDEV project**: DDEV updates the router's aliases by disconnect/reconnect | [libracoder/kiri#789](https://github.com/libracoder/kiri/issues/789) (follow-on to #418) | **fixed in 0.3.0** by #854, which shipped #810; DDEV's router fallback removed from #9167 |
| 6 | A name on two networks resolves on the wrong one: `db` in one project reaches **another project's** database | **everyone running more than one DDEV project** | [libracoder/kiri#294](https://github.com/libracoder/kiri/issues/294) | **fixed in 0.3.0** by #581. DDEV side: [ddev/ddev#9172](https://github.com/ddev/ddev/issues/9172) |
| 7 | `volume rm --force` removes a volume a container uses (data lost); Docker refuses | everyone; DDEV's `RemoveVolume` uses force | [libracoder/kiri#773](https://github.com/libracoder/kiri/issues/773) | **fixed in 0.3.0** by #866 |
| 8 | Missing command / unknown exec user reported as output and exit code, not an API error; `--entrypoint ''` broken | cosmetic for DDEV; two DDEV tests | [libracoder/kiri#1121](https://github.com/libracoder/kiri/issues/1121) (filed 2026-12-01) | `--entrypoint ''` fixed in 0.3.0; the other two remain. #9167 makes `TestRunSimpleContainer` and `TestCmdExecTerminalChild` accept them on Kiri |
| 9 | macOS: no ports below 1024 on 127.0.0.1 (macOS rule; the engine runs as the user) | **every Mac user**: DDEV's router defaults to 127.0.0.1:80/443 | not a bug as such | **fixed in 0.3.0**: Kiri binds the wildcard address and serves only loopback connections; DDEV's port hint removed from #9167 |
| 10 | Image labels dropped | `ddev delete` leaves images; image-tag checks | not reported | **fixed in 0.3.0** (#393) |
| 11 | `--volumes-from` mounts nothing | default `ddev auth ssh` (use `ddev auth ssh -f <key>`) | not reported | **fixed in 0.3.0** (#588) |
| 12 | Images with more than 58 layers can't start (overlayfs mount options exceed a page) | **DDEV's `mysql:8.4` and `mysql:9.7` (75 layers)**, on every platform | not reported | **fixed in 0.3.0** (a3b8ff0, #682) |

## Quick start (macOS, Homebrew Kiri)

Kiri 0.3.0 or later:

```bash
brew install --cask libracoder/kiri/kiri      # or: brew upgrade --cask kiri
open -a Kiri                                  # creates the `kiri` docker context
docker context use kiri                       # or: export DOCKER_CONTEXT=kiri
```

Then use DDEV as usual, at `https://<project>.ddev.site`, with as many projects
as you like. DDEV main works; #9167 only adds `docker-platform kiri` to
`ddev version`. If Kiri's own domains feature (Settings → Domains) is on, it
holds ports 80 and 443; turn it off or give DDEV other router ports. Details:
[results/macos-20261129-arm64-kiri-0.3.0.md](results/macos-20261129-arm64-kiri-0.3.0.md).

## Quick start (Linux, nested; what was actually tested)

See [docs/linux-nested-setup.md](docs/linux-nested-setup.md). In short:

```bash
git clone https://github.com/rfay/kiri && git -C kiri checkout 20261119_rfay_userns_devices
git -C kiri cherry-pick origin/20261119_rfay_archive_keep_owners   # or merge both branches
scripts/build-kiri-linux.sh kiri ~/kiri-test/bin
scripts/run-kiri-engine.sh ~/kiri-test/bin ~/kiri-test kiri-engine
export DOCKER_CONTEXT=kiri-engine DDEV_XDG_CONFIG_HOME=~/kiri-test/ddev-config
ROUTER_IP=<engine IP printed above> scripts/ddev-smoke-test.sh ~/kiri-test/proj/smoke
```

## Layout

- [TODO.md](TODO.md): next steps
- [docs/lessons-learned.md](docs/lessons-learned.md): read this before testing. Known failures and what they mean, and Kiri and DDEV details that cost time
- [docs/kiri-fixes.md](docs/kiri-fixes.md): each problem, its cause in Kiri's code, the fix, and how it was verified
- [docs/linux-nested-setup.md](docs/linux-nested-setup.md): the Linux setup used, step by step, and results
- [docs/macos-testing-plan.md](docs/macos-testing-plan.md): instructions for a macOS agent to repeat the evaluation
- [docs/ddev-side-notes.md](docs/ddev-side-notes.md): DDEV's Kiri detection, the workarounds it used to carry, and other DDEV notes
- [docs/macos-agent-prompt.md](docs/macos-agent-prompt.md): the prompt to hand a macOS agent
- `results/`: one file per test run ([macOS 2026-11-20](results/macos-20261120-arm64.md), [macOS 2026-11-22, Homebrew Kiri + DDEV #9167 + DDEV's test suites](results/macos-20261122-arm64-brew.md), [macOS 2026-11-29, Homebrew Kiri 0.3.0](results/macos-20261129-arm64-kiri-0.3.0.md), [Buildkite macos-kiri 2026-12-01](results/buildkite-20261201-macos-kiri.md))
- `scripts/`
  - `build-kiri-linux.sh`: build Kiri's static Linux engine from a checkout, in a Rust container
  - `run-kiri-engine.sh` (with `engine-entrypoint.sh`): run that engine in a privileged container and create a docker context
  - `repro-archive-owners.sh`: the #594 reproduction; prints `1234 1235 600` / `key` when fixed
  - `ddev-smoke-test.sh`: PASS/FAIL checks of a DDEV project on the current docker context (any platform)
