# Next steps with Kiri

## Waiting on upstream

- [x] **Kiri 0.3.0** (2026-11-30) shipped every fix DDEV needed: #772
      (problem 1), #854 (problem 5), #581 (problem 6), #866 (problem 7),
      loopback-only low ports on macOS (problem 9), #393, #588 and #682
      (problems 10–12). Checked on macOS 2026-11-29:
      [results](results/macos-20261129-arm64-kiri-0.3.0.md).
- [x] **libracoder/kiri#594** (ownership): fixed by #772, in 0.3.0.
- [ ] **libracoder/kiri#597** (engine in a user namespace): wait for the
      maintainers to agree on an approach. Then open a PR from
      [`rfay/kiri:20261119_rfay_userns_devices`](https://github.com/rfay/kiri/tree/20261119_rfay_userns_devices),
      adding a `tests/linux-host.sh` case if they want one.

## New Kiri issues from the 2026-11-22 macOS run (not filed yet)

Ready-to-post drafts, each with a standalone repro and Kiri's and Docker's
output, are in [issues/](issues/README.md); post them from your own `gh`
(this repo's sessions can't attach `libracoder/kiri`).

- [x] **Problem 12, more than 58 layers**: already fixed on Kiri main
      (a3b8ff0, libracoder/kiri#682, 2026-11-21); not filed. Needs a release.
- [x] **Problem 6, multi-network name resolution**: already reported as
      libracoder/kiri#294 and fixed on Kiri main by #581; not filed. Needs a
      release. DDEV side: ddev/ddev#9172.
- [x] **Problem 7, `volume rm --force` removes a volume in use**: filed as
      [libracoder/kiri#773](https://github.com/libracoder/kiri/issues/773).
- [x] #773 fixed by libracoder/kiri#866, in 0.3.0; draft PR
      [libracoder/kiri#781](https://github.com/libracoder/kiri/pull/781) is closed.
- [x] Problem 9, macOS low ports on 127.0.0.1: fixed in 0.3.0 (wildcard bind,
      loopback connections only).
- [x] Problem 8 (missing command and unknown exec user reported as output, not
      an API error): filed 2026-12-01 as
      [libracoder/kiri#1121](https://github.com/libracoder/kiri/issues/1121)
      ([draft](issues/05-start-errors.md)), after it failed two DDEV tests in
      Buildkite. `--entrypoint ''` is fixed in 0.3.0.
- [ ] When #1121 is fixed and released, drop the `IsKiri()` branches in
      `TestRunSimpleContainer` and `TestCmdExecTerminalChild` (#9167).
- [x] #393 (image labels) and #588 (`--volumes-from`) released in 0.3.0.

## Problem 5: a running container can't leave its first network

- [x] Filed as [libracoder/kiri#789](https://github.com/libracoder/kiri/issues/789)
      (2026-11-23), with a plain `docker` repro run on Kiri 0.2.2 and Docker
      (OrbStack). Fix in draft PR
      [libracoder/kiri#810](https://github.com/libracoder/kiri/pull/810),
      shipped through #854 in 0.3.0. #9167's router fallback is removed.

## macOS: the Finder mount hangs (not filed yet)

What this is: Kiri shows every container's files in Finder. The engine runs a
small NFS server on a Unix socket (`~/.kiri/files/nfs.sock`) and mounts it
read-only at `~/Kiri` (`~/Kiri Ddev` for the dev build), with one folder per
container (`~/Kiri/<container>/etc/…`). It has nothing to do with DDEV's
project files, which use virtiofs bind mounts or Mutagen. DDEV never touches
`~/Kiri`.

What happened on 2026-11-20 (engines started with `kiri daemon` from a
terminal, not by opening the app):

- `mount` showed both mounts, but `ls ~/Kiri` and `ls ~/"Kiri Ddev"` hung
  on every attempt, including right after a clean restart of the dev engine
  (a fresh mount).
- Kiri's e2e suite stalled in its "container files in Finder" section: a
  `shasum` of a file under the mount stayed stuck in the kernel, and the run
  never finished.
- Stopping the engine (SIGTERM) logged `engine shutting down signal=15`, but it
  kept serving requests: shutdown runs `umount -f ~/Kiri Ddev`, which waited on
  that stuck process. Killing the process let the shutdown finish.

Why it matters: DDEV works without it. But anything that walks the home
folder (Finder, Spotlight, backups, `find ~`) can hang on a dead `~/Kiri`,
and a stuck reader stops Kiri from quitting.

On 2026-11-29, with Kiri 0.3.0 opened by `open -a Kiri`, `ls ~/Kiri` worked.
It may have been how the engine was started, or a 0.2.2 bug.

Before filing:

- [x] Reproduce with the app opened normally (`open -a Kiri`), not
      `kiri daemon`, on a Mac where someone can answer prompts. If it works
      there, the cause may be how the engine was started (or a macOS prompt
      nobody could answer), and it may not be a Kiri bug.
- [ ] If it still hangs, collect `kiri diag logs --engine`, `mount | grep Kiri`,
      and whether `~/.kiri/files/nfs.sock` accepts a connection.
- [ ] File it with Kiri's bug form, from your own `gh`.

## macOS: notes that don't need action

- Kiri logs `the VM's NAT network is still unreachable; published ports keep
  going over vsock … No route to host (os error 65)` on an unattended Mac. It's
  macOS Local Network privacy, as with Apple's container runtime on the
  testbots. Kiri falls back to vsock and published ports work. Worth one
  sentence in the Finder or problem 5 issue only if a maintainer asks about
  the environment.

## DDEV

- [ ] Watch CI on [ddev/ddev#9167](https://github.com/ddev/ddev/pull/9167)
      (Docker rootless fix 10c275d09), [#9171](https://github.com/ddev/ddev/pull/9171),
      [#9173](https://github.com/ddev/ddev/pull/9173) and
      [#9176](https://github.com/ddev/ddev/pull/9176); mark them ready when green.
- [x] Retested on Kiri 0.3.0 (2026-11-29): every problem is gone, problem 5
      included. #9167 was rebased on main and cut down to Kiri detection
      (358b336).
- [ ] Decide whether #9167 (now only `docker-platform kiri` and a
      `TestConfigValidate` fix) is worth marking ready.

- [x] The cross-provider checks planned for #9167 (Podman `copyUIDGID`,
      router fallback) no longer apply: those changes are gone.
- [x] `IsKiri()` and `docker-platform kiri` on the #9167 branch.
      `IsKiriMacOS()` and the macOS port hint were removed in 358b336.
- [x] PostgreSQL 15–17 snapshot restore on macOS: a DDEV regression from
      #8379, reproduced on OrbStack, fixed in draft PR
      [ddev/ddev#9171](https://github.com/ddev/ddev/pull/9171) with a test that
      runs on macOS CI
      ([docs/ddev-side-notes.md](docs/ddev-side-notes.md#found-by-running-ddevs-tests-on-kiri-not-kiri-problems)).
- [ ] Separate DDEV fixes: `TestProcessHooks` (stale expected output) and
      `TestUtilityDiagnoseCmd/OutsideHomeDirectory` (copies into an existing
      directory). Both only run with `DDEV_RUN_TEST_ANYWAY`/`DDEV_TEST_OUTSIDE_HOME`.
- [x] A Kiri CI job for DDEV: Buildkite pipeline
      [`macos-kiri`](https://buildkite.com/ddev/macos-kiri) (2026-11-30),
      `main` only, on `tb-macos-arm64-5`, `-6` and `-7` with tag `kiri=true`.
      Kiri's domain ports are moved to 38080/38443 so DDEV's router keeps
      80/443 ([results](results/buildkite-20261201-macos-kiri.md)).
- [ ] Watch [macos-kiri build 4](https://buildkite.com/ddev/macos-kiri/builds/4),
      the first run with #9167's test changes for problem 8. Then decide on
      marking #9167 ready.

## Testing

- [x] Run the macOS evaluation (2026-11-20, M1, macOS 27.2.1):
      [results/macos-20261120-arm64.md](results/macos-20261120-arm64.md).
      Released Kiri with released DDEV works one project at a time; the DDEV
      workaround branch works with two; #595 passes. Review the results file
      before posting its #595 section.
- [x] Homebrew Kiri opened as an app, with DDEV #9167 and DDEV's full test
      suites (2026-11-22):
      [results/macos-20261122-arm64-brew.md](results/macos-20261122-arm64-brew.md).
      DDEV's default ports can't work on Kiri on a Mac at all (problem 9).
- [ ] `TestDebugRebuildCmd`: xhgui never got healthy inside the test (2 of 2)
      but always did by hand. Look again if it shows up elsewhere.
- [x] Finder mount rechecked with the app opened normally (0.3.0): works.
- [x] Rerun DDEV's tests on Kiri 0.3.0: Buildkite build 3 (2026-12-01,
      `GOTEST_SHORT`) passed all but the two problem-8 tests.
- [ ] A run without `GOTEST_SHORT` (every test site) on Kiri 0.3.0 hasn't
      happened yet.
- [ ] Try Kiri installed normally on Linux (`.deb` with systemd, not nested),
      where only #594 should matter. The `host.docker.internal` check is a
      real test there.
- [ ] Windows/WSL2: not planned yet.
