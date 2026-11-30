# DDEV-side notes

## Now (Kiri 0.3.0)

Kiri 0.3.0 fixed what the workarounds below were for, so on 2026-11-29
[ddev/ddev#9167](https://github.com/ddev/ddev/pull/9167) was rebased on main
0f744c952 and cut down (358b336, "refactor: drop Kiri workarounds that Kiri
0.3.0 makes unnecessary"). It removed the `copyUIDGID` copy, the router
recreation fallback, `IsKiriMacOS()`, the macOS port hint, and every Kiri test
skip or exception. What's left, retitled "feat: detect Kiri as a Docker
provider":

- `dockerutil.IsKiri()`: `ddev version` reports `docker-platform kiri`, and
  `ddev utility port-diagnose` says "Kiri".
- `TestConfigValidate` uses the router's HTTP port, so it passes on any
  provider run with 8080/8443.

Tested on Homebrew Kiri 0.3.0 on macOS with default router ports
([results](../results/macos-20261129-arm64-kiri-0.3.0.md)). DDEV main without
#9167 should behave the same, since only detection differs.

## Workaround branch (history, before Kiri 0.3.0)

[`rfay/ddev:20261120_rfay_kiri_ca_copyuidgid`](https://github.com/rfay/ddev/compare/main...rfay:ddev:20261120_rfay_kiri_ca_copyuidgid),
now draft PR [ddev/ddev#9167](https://github.com/ddev/ddev/pull/9167) (first
commit 1fb3805 on main 85dcf05), makes DDEV work on Kiri releases without
either Kiri fix:

1. **CA copy with `copyUIDGID`** (`pkg/ddevapp/caroot.go`, new
   `dockerutil.CopyArchiveToContainerAsUser`). Kiri keeps the archive's owners
   when `copyUIDGID` is set, and Docker gives the files to the container's
   configured user. The web container's user is `$DDEV_UID:$DDEV_GID`, the same
   owner DDEV writes into the tar, so on Docker nothing changes.
2. **Router alias fallback** (`pkg/ddevapp/router.go`). If updating the
   running router's network aliases in place fails, the router is recreated,
   as before the in-place update was added.

Tested:

| Engine | Result |
|---|---|
| Kiri (nested Linux) without #595, old DDEV | web container exits: `failed to read the CA key` (control) |
| Kiri (nested Linux) without #595, this branch | two projects at once; smoke test 17/18 on each (the one failure is the nesting-only host check); the second start recreated the router |
| Docker 29.9.3, this branch, router already running for other projects | CA files `1000:1000` in web; both projects answer over HTTPS; router updated in place, not recreated (still the container from two days earlier) |

`golangci-lint` on `pkg/ddevapp` and `pkg/dockerutil` reports 0 issues. DDEV's
own test suite wasn't run (it needs the workspace-wide Docker lock and
`ddev poweroff`). Not tried with Podman, Colima, OrbStack, Rancher Desktop or
Docker Desktop.

On macOS with Homebrew Kiri 0.2.2 (2026-11-22,
[results](../results/macos-20261122-arm64-brew.md)): two projects at once,
18/18 smoke checks each, CA owned `505 20`, router recreated for the second
project. The PR's base fails with the CA error. DDEV's `testpkg` and
`testcmd` were run against Kiri; see the results file.

A second commit on the branch (2f098e9) adds:

3. **`dockerutil.IsKiri()` / `IsKiriMacOS()`**; `ddev version` reports
   `docker-platform kiri`, and `ddev utility port-diagnose` says "Kiri".
4. **A hint when the router can't bind 127.0.0.1:80/443 on Kiri/macOS**
   (`pkg/ddevapp/router.go`): use unprivileged router ports.
5. **Test skips** for the tests that need 80/443, on Kiri/macOS, next to the
   existing rootless-Podman-on-macOS skips.

A third commit fixes `TestConfigValidate`, which requested
`http://x.ddev.site/` (port 80) whatever the router port was; it fails on any
provider run with 8080/8443 (rootless Podman, socktainer, Kiri on macOS).

Later commits:

- febdd83: on Kiri, `TestRouterNotRebuiltOnHostnameChange` skips, and
  `TestRouterPortSubstitutionPersistsAcrossProjects` accepts a recreated
  router. It still checks that the substitute ports survive, and they do.
- 10c275d09: CI's Docker rootless job failed `TestWebCAROOTCopied` (CA owned
  by `0`, test expected the runner's uid `1001`). With `copyUIDGID` the CA
  belongs to the web container's configured user, which is `0:0` on Docker
  rootless with bind mounts (the host user is root in that user namespace).
  That's the right owner; the test now compares with the web container's
  `Config.User`. Passes on OrbStack; needs a CI rerun to confirm rootless.

Related DDEV PRs from the same work, none Kiri-specific:

- [ddev/ddev#9171](https://github.com/ddev/ddev/pull/9171): PostgreSQL 15–17
  snapshot restore on macOS (below).
- [ddev/ddev#9173](https://github.com/ddev/ddev/pull/9173): no service-name
  aliases on `ddev_default` (#8995), which makes short names project-local on
  any engine; see problem 6 and [ddev/ddev#9172](https://github.com/ddev/ddev/issues/9172).
- [ddev/ddev#9176](https://github.com/ddev/ddev/pull/9176):
  `PostgresDefaultVersion` 14 → 18. It's only the prompt's first offer, but
  most PostgreSQL tests run it, which is why 15–17 regressions went untested.

## Found by running DDEV's tests on Kiri, not Kiri problems

- **PostgreSQL 15–17 snapshot restore on macOS: a DDEV bug, not Kiri's.**
  Seen on Kiri and reproduced on OrbStack (2026-11-23); fixed in draft PR
  [ddev/ddev#9171](https://github.com/ddev/ddev/pull/9171). The restore
  appends to `/etc/postgresql/conf.d/recovery.conf` as the container user
  (`505:20` on a Mac). Since #8379 (2026-05-27) the db image does
  `chgrp "$username" /etc/postgresql/conf.d` (before: `chmod 777`). On macOS
  gid 20 already exists in the image (`dialout`), so the user's own group
  gets gid 1000, and the gid-20 container can't write there:
  `Permission denied`, and the db container exits. 9–14 are fine because
  their upstream images give `/etc/postgresql` to postgres (999), which DDEV
  re-owns; 18 passes `-c restore_command=true` instead. The fix:
  `chgrp "$gid"`, as the rest of #8379 already does.

  **Why DDEV's tests missed it:** the only test that restores a PostgreSQL
  snapshot in a container, `TestDdevAllDatabases`, is skipped with
  `GOTEST_SHORT`. It runs only in the "Test All Project Types" job, on Linux,
  where it passes (every version from 9 to 18 restored in the latest main
  run), because the runner's gid is free in the image and `chgrp "$username"`
  happens to hit the right gid. The macOS jobs, where gid 20 collides, run
  with `GOTEST_SHORT=16`. #9171 adds `TestPostgresSnapshotRestore`
  (PostgreSQL 17, not skipped with `GOTEST_SHORT`). It fails without the fix
  and passes with it on OrbStack. A first version used the default (14),
  which isn't affected, and passed without the fix.
- **`TestUtilityDiagnoseCmd/OutsideHomeDirectory`** only runs with
  `DDEV_TEST_OUTSIDE_HOME=true` (set on this runner), and then always fails:
  it creates the temp directory and then calls `fileutil.CopyDir`, which
  refuses an existing destination.
- **`DDEV_RUN_TEST_ANYWAY=true`** in the runner's environment overrides
  `GOTEST_SHORT`, so `GOTEST_SHORT=true` still ran the full suites.

## Provider detection

`docker info` on Kiri reports `OperatingSystem: Kiri`, `Name: kiri`, and
`Runtimes: kiri`. `docker version` reports `Platform.Name: Kiri` and a `Kiri`
component with Kiri's own version (the Engine version is reported as 27.5.1,
API 1.47). DDEV's provider checks in `pkg/dockerutil/providers.go`
(`IsDockerDesktop`, `IsOrbStack`, `IsColima`, …) don't match, so Kiri is
handled as generic Docker. `IsKiri()` is on the PR branch; `IsKiriMacOS()` was
removed with the macOS port workaround (358b336).

## host.docker.internal / Xdebug

`pkg/dockerutil/host_docker_internal.go` uses `host-gateway` in `extra_hosts`
on Linux and sets nothing on macOS (except for Colima, which gets a fixed IP),
relying on the engine's built-in name. Kiri claims both:
`host.docker.internal` is built in, and `host-gateway` maps to the default
bridge's gateway on Linux and `198.19.248.254` on a Mac. This needs checking on
a Mac and on a normal Linux install (the smoke test's host-reachability check).

## Before proposing the branch upstream

With only detection left, #9167 changes nothing on other providers, so the
earlier concerns (Podman's `copyUIDGID` handling, whether the router fallback
is wanted generally) no longer apply.

## Router ports on a Mac

Kiri's Mac app claims host ports 80 and 443 for `http(s)://<name>.kiri.local`
routing when that feature is on. (Kiri's own e2e notes say "there is one pair
of ports 80 and 443 on a Mac, and the installed Kiri has them".) DDEV's router
wants the same ports by default. Either turn Kiri's domains off (Settings →
Domains), or give DDEV other router ports. DDEV's port-conflict message could
mention Kiri the way it mentions other tools.

**Fixed in Kiri 0.3.0** (see problem 9 in [kiri-fixes.md](kiri-fixes.md)):
DDEV's router runs on 127.0.0.1:80/443. The rest of this section describes
Kiri 0.2.2.

Found 2026-11-22: **Kiri on macOS can't publish any port
below 1024 on 127.0.0.1 at all**, domains or not, because its engine runs as
the user and macOS allows unprivileged low ports only on the wildcard address
(details in the [results](../results/macos-20261122-arm64-brew.md#why-000080-works-and-12700180-doesnt)).
So on a Mac, Kiri needs `ddev config global --router-http-port=8080
--router-https-port=8443`, like rootless Podman and socktainer. DDEV's CI
already does that for those two (`.buildkite/test.sh`); a Kiri job would need
the same. Remember that the router publishes the ports of *every* running
project, so one project with 80/443 makes the router fail for all of them.
