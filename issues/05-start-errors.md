Title: Failed exec and container starts exit 127 instead of returning an API error

Posted as [libracoder/kiri#1121](https://github.com/libracoder/kiri/issues/1121) on 2026-12-01.

### Kiri version and system

Kiri 0.3.0 (engine reports 27.5.1), macOS 27.0.1 on Apple silicon. Installed with `brew install --cask libracoder/kiri/kiri`.

### What you did

```bash
export DOCKER_CONTEXT=kiri
docker run -d --name kiri-cmp busybox:latest sleep 300
docker exec -u nosuchuser kiri-cmp true; echo "exit=$?"
docker run --rm busybox:latest nocommandbythatname; echo "exit=$?"
docker rm -f kiri-cmp
```

### What happened

Both commands started a process, wrote the error to its stderr, and exited with code 127:

```text
kiri: cannot start container: user: unknown user nosuchuser
exit=127
kiri: cannot start container: nocommandbythatname: executable file not found in $PATH
exit=127
```

Over the API, exec start and container start succeed. The error then arrives in the attached output stream, and the exit code is 127.

### What you expected instead

Docker Engine 29.8.2 fails both requests with an API error, and the process writes nothing to its streams:

```text
Error response from daemon: unable to find user nosuchuser: no matching entries in passwd file
exit=1
docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "nocommandbythatname": executable file not found in $PATH
exit=127
```

When the user or command can't be resolved, return an error from exec start and container start, as Docker does.

### Anything else

DDEV's test suite found this. A client that copies the exec output to its user and also reports the error prints the message twice. A client that checks for a start error instead of a non-zero exit code treats the failure as a command that ran.
