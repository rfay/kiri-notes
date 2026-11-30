# macOS results, 2026-11-29, arm64: Homebrew Kiri 0.3.0

Run by an agent on the shared Mac test machine (Apple M1), after
`brew upgrade --cask kiri` from 0.2.2 to 0.3.0 and `open -a Kiri`. The upgrade
needed nothing at the GUI. The question was which problems 0.3.0 fixes, and
how much of [ddev/ddev#9167](https://github.com/ddev/ddev/pull/9167) DDEV
still needs.

## Summary

- **DDEV works on Kiri 0.3.0 with its default settings**, router ports 80/443
  included. Two projects ran at once, 18/18 smoke checks each, and the second
  start updated the running router in place (`ddev-router already running,
  pushing new config`).
- Problems 1, 5, 6, 7, 9, 10, 11 and 12 are gone. Problem 8 is partly fixed.
  Each one was checked directly; see the table.
- #9167 was cut down to Kiri detection (`docker-platform kiri`, and "Kiri" in
  `ddev utility port-diagnose`) and a generic test fix. Its workarounds (CA
  copy with `copyUIDGID`, router recreation fallback, macOS port hint, Kiri
  test skips) were removed in 358b336. Upstream main has only these four lines
  less, so main should behave the same, but this run used the PR build.

## Setup

- Kiri 0.3.0 from Homebrew (`/Applications/Kiri.app`, `CFBundleShortVersionString
  0.3.0`). `docker version` still reports Engine 27.5.1, API 1.47.
- DDEV built from #9167 at 358b336 (upstream main 0f744c952 plus Kiri
  detection), with `DDEV_XDG_CONFIG_HOME` pointing to a config of its own:
  router ports 80/443, and `traefik_monitor_port` 11999 because another
  session's OrbStack router held 10999.

## Problems, rechecked

| | Problem | 0.3.0 | How checked |
|---|---|---|---|
| 1 | `docker cp` gives files to root | **fixed** (libracoder/kiri#772) | A tar with a `505:20` mode-600 file, copied into a container: `505:20 600`. In DDEV the CA was `505:20`, and `TestWebCAROOTCopied` passed with main's version of the test |
| 5 | Running container can't leave its first network | **fixed** (libracoder/kiri#854, which shipped #810) | `docker network disconnect bridge` on a running container on two networks, then `connect --alias foo bridge`: both succeed. DDEV updates the router in place |
| 6 | `db` resolves to another project's database | **fixed** (libracoder/kiri#581) | Two projects: `select @@hostname` from each web container returns its own db (`k030-smoke1-db`, `k030-smoke2-db`). `TestNetworkAliases*` pass |
| 7 | `volume rm --force` removes a volume in use | **fixed** (libracoder/kiri#866) | `Error response from daemon: remove kv-…: volume is in use - [kt2-…]` |
| 8 | Small API differences | **partly** | `--entrypoint ''` now runs the command. A missing command still starts the container (`docker run -d busybox nosuchcmd` returns an ID; it exits 127), and `exec -u nosuchuser` still writes `kiri: cannot start container: user: unknown user nosuchuser` as output with exit 127 instead of an API error |
| 9 | macOS: no ports below 1024 on 127.0.0.1 | **fixed** | See below. DDEV's router runs on 127.0.0.1:80/443, and `TestGetWebContainerDirectURLsWithGenericWebserver/default_router_ports` passes |
| 10 | Image labels dropped | **fixed** | `LABEL com.ddev.test=yes` survives `docker build` |
| 11 | `--volumes-from` mounts nothing | **fixed** | A file written to a volume by one container is read through `--volumes-from` |
| 12 | Images with more than 58 layers can't start | **fixed** | A 71-layer image runs, and a `mysql:8.4` project starts (`8.4.13`) |

The Finder mount (`~/Kiri`, NFS) lists normally with the app opened by
`open -a Kiri`, so the hang seen on 2026-11-20 with `kiri daemon` didn't
happen this time.

### How 0.3.0 publishes 127.0.0.1:80

For `-p 127.0.0.1:80:80`, `lsof` shows Kiri listening on `*:80`, not on
`127.0.0.1:80`. That's the wildcard address macOS allows an unprivileged
process to bind below 1024. Kiri then serves only loopback connections: from
the Mac's LAN address (192.168.50.10) the connection is reset (curl exit 56).
For an unprivileged port, `-p 127.0.0.1:1080:80` still listens on
`127.0.0.1:1080`, and the LAN address is refused (curl exit 7). So the port
shows as open on the LAN, but serves nothing there.

## Smoke test

`scripts/ddev-smoke-test.sh` on two projects, one after the other, both left
running: **18/18 each**, router on 80/443:

```text
engine: Kiri 27.5.1 context=kiri
PASS ddev start (21s)
PASS http via router :80
PASS https via router :443 (mkcert CA)
PASS ddev exec
PASS web runs as host uid
PASS bind mount: host file visible
PASS bind mount: container file owned by host user
PASS mysql
PASS snapshot
PASS snapshot restore
PASS data back after restore
PASS export-db
PASS composer
PASS mailpit
PASS host.docker.internal resolves
PASS web container reaches host via host.docker.internal:32338
PASS ddev restart (19s)
PASS http after restart
```

The second project's start log: `ddev-router already running, pushing new
config... ready in 3.3s`.

## DDEV tests

These tests, which #9167 had skipped or relaxed on Kiri, passed against
0.3.0 with #9167's workarounds removed:

- `TestWebCAROOTCopied`
- `TestConfigValidate`
- `TestGetWebContainerDirectURLsWithGenericWebserver` (default and busy router ports)
- `TestNetworkAliases`, `TestNetworkAliasesDifferentPorts`

Not run: `TestRouterNotRebuiltOnHostnameChange` and
`TestRouterPortSubstitutionPersistsAcrossProjects`, which call `PowerOff`,
not allowed on this shared machine. The manual two-project start covers the
in-place router update they check. The full `testpkg`/`testcmd` suites weren't
rerun.
