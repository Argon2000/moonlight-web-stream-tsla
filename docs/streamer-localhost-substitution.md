# Streamer localhost substitution and the same-host check

## What the streamer does

Before connecting, the streamer TCP-probes `127.0.0.1:<host_http_port>`. If
something answers, it assumes the Sunshine for that host entry runs on the same
machine and replaces the recorded host address with `127.0.0.1`. This avoids
DNS and NAT hairpin problems when moonlight-web and Sunshine genuinely share a
host, and it enables the loopback packet-size raise (1024 -> 1392).

## The bug this fixes

The probe only checked that *a port was open* — not *whose* Sunshine it was.
On a machine that runs its own Sunshine (for example as a second, fallback
stream host on the standard 47989 port family), **every** host entry whose
`host_http_port` matched the local Sunshine's port was redirected to the local
machine:

- The entry for the machine itself kept working — the redirect was accidentally
  correct, so the bug was invisible there.
- Entries for *other* PCs connected to the local Sunshine instead. The TLS
  handshake then verified the pinned server certificate of the *intended* host
  against the certificate presented by the *local* Sunshine and failed
  immediately: `certificate verify failed`, `PeerDisconnect`, and zero packets
  ever sent toward the real host. Pairing, permissions and re-adding the host
  did not help, because the substitution happens before the connection is
  built.

Log signature of the bug:

```
[Stream] Using local address 127.0.0.1 instead of <remote-host-ip>
[Stream] failed to start moonlight stream: ... url: "https://127.0.0.1:47984/serverinfo" ... certificate verify failed
```

## The fix

`try_localhost` now fetches `serverinfo` from both `127.0.0.1:<port>` and the
recorded host address (3 s timeout each, in parallel) and substitutes localhost
**only when the two `uniqueid` fields match** — i.e. the loopback listener
really is the same Sunshine instance the entry points at.

| Loopback listener | Remote reachable | uniqueids | Result |
|---|---|---|---|
| none | any | — | use recorded address (unchanged) |
| Sunshine | yes | match | use `127.0.0.1` (optimization kept) |
| Sunshine | yes | differ | use recorded address; logs `not using localhost` |
| Sunshine | no | — | use recorded address (stream fails normally) |

When the recorded host is asleep or unreachable there is no uniqueid to
compare, so nothing is substituted — the same outcome the old code produced for
a host that genuinely was not local.

## Rebuilding the patched streamer

The streamer is a workspace member; a release build of just that binary is
enough:

```sh
git submodule update --init   # moonlight-common-c is required
apt-get install -y build-essential cmake pkg-config libclang-dev  # bindgen
cargo build --release -p streamer
```

Toolchain notes (branch `fix/localhost-uniqueid-check`):

- `printf-compat` is pinned to `0.5.0`: `0.2.1` used `VaList::arg`, renamed to
  `next_arg` in nightlies from April 2026.
- `c_variadic` stabilized in Rust 1.99, so the `#![feature(c_variadic)]` gate
  in `moonlight-common` was removed and the code builds on stable.
- `printf_compat::format` takes the `VaList` directly in 0.5.x — pass `args`,
  not `args.as_va_list()`.

## Deploying into a read-only container

If the moonlight-web image runs with a read-only root filesystem, `docker cp`
into `/app` fails. The config directory is a writable bind mount, and
`config.json` supports a `streamer_path` override (default `./streamer`), so:

1. Copy the built binary into the config volume on the host
   (e.g. `<config-dir>/streamer`, visible in-container as
   `<config-mount>/streamer`).
2. Add `"streamer_path": "<config-mount>/streamer"` to `config.json`.
3. Restart the container.

Caveat: `docker cp` into a container writes files owned by root; if you use it
to push `config.json` back in, the `web-server` process (typically uid 10001)
will fail to read it and crash-loop with `failed to read './server/config.json':
Permission denied`. Fix ownership with `chown 10001:10001 config.json` on the
host side of the bind mount.

Because both the binary and the config live in the mounted volume, this
survives container restarts and recreates. It does not survive deleting the
volume or rebuilding the deployment from scratch — keep the branch.
