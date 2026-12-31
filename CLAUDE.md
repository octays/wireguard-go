# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`wg-corplink` is a fork of [WireGuard/wireguard-go](https://github.com/WireGuard/wireguard-go) (module path `golang.zx2c4.com/wireguard`, kept from upstream) maintained for [corplink-rs](https://github.com/PinkD/corplink-rs). The `libwg` branch exists to ship the fork as a C static library. The standalone `wireguard-go` binary still builds here, but the README points binary users to the fork's `master` branch.

**Not wire-compatible with standard WireGuard.** `device/noise-protocol.go` mixes `corplink.WGIdentifier` (`corplink/const.go`) into the Noise handshake's initial hash instead of upstream's `WGIdentifier`, so only peers that use the same modified identifier can complete a handshake. `wg` tooling still works, because it only reads and writes config over UAPI.

The fork's own code is limited to `libwg/`, `corplink/`, `common/map.go`, `conn/bind_tcp*.go`, the `TcpBind.SetMark` methods in `conn/mark_*.go`, `handleCorplinkOperation` in `device/uapi.go`, the identifier line in `device/noise-protocol.go`, `tun.CurrentTun` in `tun/tun*.go`, and `Makefile` / `README.md` / `.gitignore` / `go.mod`. Everything else is upstream.

## Build

```sh
make libwg   # libwg.a + libwg.h (c-archive; needs CGO and a C compiler)
make         # standalone wireguard-go binary
make clean   # removes only the binary; libwg.{a,h} and version.go stay
```

`version.go` and `libwg/version.go` are generated and gitignored, and both `main` packages fail with `undefined: Version` without them. The Makefile derives them from `git describe --dirty`, which needs an **annotated** tag reachable from `HEAD`. Without one, generation silently no-ops (a lightweight tag is not enough), which also breaks `go build ./...`, `go vet ./...`, and the root package's `TestFormatting`. Fix once with `git tag -a 0.0.0 -m "local build tag"` (upstream tags carry no `v` prefix, and `--version` adds one), or write `version.go` by hand (`package main` plus `const Version = "..."`) and copy it to `libwg/version.go`.

Only the host OS is compiled by default. `corplink/link_*.go`, `tun/tun_*.go`, and `libwg/device*.go` are build-tagged per platform, so after touching them, compile-check the other targets. This works from macOS with zig installed. It is a compile check only; cross-linking a real `libwg.a` from macOS is unverified.

```sh
GOOS=linux   GOARCH=amd64 CGO_ENABLED=1 CC="zig cc -target x86_64-linux-gnu"   go build ./...
GOOS=windows GOARCH=amd64 CGO_ENABLED=1 CC="zig cc -target x86_64-windows-gnu" go build ./...
```

## Test

```sh
go test ./...                          # whole tree; needs version.go (see above)
go test ./conn -run 'TestTCPBind' -v   # one package / pattern
go test -race ./conn ./device
gofmt -l .                             # must print nothing
```

- `TestFormatting` (`format_test.go`, root package) fails on any `.go` file in the tree that is not gofmt-formatted, so format before committing.
- Unit tests need no privileges: `device` tests use in-memory channel TUNs (`tun/tuntest`) and loopback sockets. `libwg` has no tests.
- `go vet ./...` reports one `copylocks` warning in upstream's `device/pools_test.go`. It is known and does not affect `go test`.
- `tests/netns.sh` is a Linux-only integration harness that needs root plus `wg`, `iperf3`, `ncat`, and `nmap`. It takes the path to a built `wireguard-go` binary.

## Architecture

### Upstream core

`device.NewDevice(tunDevice tun.Device, bind conn.Bind, logger)` wires the WireGuard state machine to two pluggable interfaces. The fork extends both instead of modifying the core.

- **Pipeline** (`device/send.go`, `device/receive.go`, `device/channels.go`): `NewDevice` starts per-CPU `RoutineHandshake`, `RoutineEncryption`, and `RoutineDecryption` workers over three ref-counted queues, plus `RoutineReadFromTUN` and `RoutineTUNEventReader`. `Up()` (and `listen_port` changes) call `BindUpdate()`, which opens the bind and starts one `RoutineReceiveIncoming` per receive func. Crypto runs in parallel; delivery order is kept by locking each batch of packets until its crypto worker finishes, and by each `Peer`'s `RoutineSequentialSender` / `RoutineSequentialReceiver`.
- **Config** (`device/uapi.go`, `ipc/`): the cross-platform text protocol. `IpcSetOperation` and `IpcGetOperation` are the in-process entry points that everything else builds on.
- **Bringing the device up is indirect on Unix**: the TUN implementations watch kernel interface flags and emit `tun.EventUp`, which `RoutineTUNEventReader` turns into `device.Up()`. Windows has no such event.

### Fork: `libwg/` (C ABI)

`package main` built with `-buildmode=c-archive`. `libwg.h` exports four functions; the Rust caller does everything else through `uapi`.

- `startWg(logLevel, protocol, interfaceName)` uses a kernel TUN. `protocol` 0 selects `conn.NewDefaultBind()` (UDP) and 1 selects `conn.NewTCPBind()`. The device is left down until the interface is brought up (see the `up=` key below); on Windows, `libwg/device_windows.go` calls `Up()` immediately.
- `startWgNetstack(logLevel, protocol, addresses, dnsServers, socksListen, socksUser, socksPass, mtu)` needs no TUN, routes, or root. A gVisor netstack (`tun/netstack`) is the TUN device, and traffic leaves through a SOCKS5 proxy (`libwg/socks5.go`) that dials and resolves inside the tunnel. It calls `Up()` itself.
- `uapi(cmdStr)` takes `"set=1\n<config>"` or `"get=1"` and returns `errno=N\n\n` as a `C.CString`.
- `stopWg()` closes the device. It does not stop the SOCKS5 listener.

`logLevel` is 0 (silent), 1 (error), or 2 (verbose). State is process-global (`wgDevice`, `logger`, `tnet`), so there is one device per process.

### Fork: `corplink/` and the extra UAPI keys

`IpcSetOperation` passes **every** line through `handleCorplinkOperation` before the standard device/peer handling. It claims four non-standard keys (`up=true|false`, `mtu=N`, `address=IP/LEN`, `route=CIDR`) and applies them to the **host OS interface** returned by `tun.device.Name()`, using the per-OS code in `corplink/link_*.go` (netlink on Linux, ioctl on macOS, `winipcfg` on Windows). Consequences:

- The keys are accepted inside peer sections too, because the hook runs before the device/peer split.
- `up=true` only flips the kernel interface flag. The WireGuard device comes up through the `tun.EventUp` path, which is why only Windows needs the explicit `Up()` in `startWg`.
- In netstack mode the TUN is named `"go"`, so these keys address a non-existent interface. On macOS, `SetInterfaceAddress` panics when its ioctl fails.
- Windows takes the Wintun LUID from the package global `tun.CurrentTun`, which the `CreateTUN*` functions set and nothing clears. A single native TUN per process is assumed.

### Fork: `TcpBind` (`conn/bind_tcp.go`)

A `conn.Bind` that carries WireGuard messages over TCP instead of UDP. Each message is framed as a 4-byte little-endian length followed by the payload. One TCP connection is kept per peer endpoint (keyed by `ip:port`), dialed lazily on the first `Send` or accepted from the listener. A goroutine per connection feeds an unbuffered channel that the single `ReceiveFunc` drains, one packet per call. Endpoints are `*StdNetEndpoint`, shared with the UDP bind.

## Syncing with upstream

Upstream is `https://github.com/WireGuard/wireguard-go.git` (`master`). `origin` is the fork's own repo and no upstream remote is configured, so fetch and merge directly:

```sh
git fetch https://github.com/WireGuard/wireguard-go.git master
git merge FETCH_HEAD
```

Expected conflicts and how to resolve them:

- `version.go`: modified upstream, deleted here. Keep it deleted (`git rm version.go`).
- `README.md`: rewritten here. Keep ours.
- `go.mod` / `go.sum`: this fork is upstream's dependencies plus the `// wg-corplink` block (`go-socks5`, `vishvananda/netlink`, `golang.zx2c4.com/wireguard/windows`). Take the newer version of each module and keep the block. Then start `go.sum` from the upstream side and run `go mod tidy`, which appends missing lines but does not remove conflict markers.

Upstream also edits the files that carry the fork's hooks, so a clean textual merge does not prove the hooks survived. After merging, check each one, run the builds and tests above, and confirm that `git diff FETCH_HEAD --stat` lists only the fork's files.

| Hook | File(s) | What to confirm |
| --- | --- | --- |
| Handshake identifier | `device/noise-protocol.go` | `init()` mixes `corplink.WGIdentifier` |
| Extra UAPI keys | `device/uapi.go` | `handleCorplinkOperation` is called at the top of the `IpcSetOperation` loop |
| TCP fwmark | `conn/mark_default.go`, `conn/mark_unix.go` | `func (t *TcpBind) SetMark` is present in both |
| Native TUN handle | `tun/tun_darwin.go`, `tun/tun_linux.go`, `tun/tun_windows.go` | `CurrentTun = tun` in each `Create*`; Windows `CreateTUN` still passes `0` for MTU |
