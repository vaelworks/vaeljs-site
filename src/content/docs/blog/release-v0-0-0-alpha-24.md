---
title: VaelJS v0.0.0-alpha.24 — npm peer auto-install, URLPattern, BYOB streams, WebSocket, and REPL
description: VaelJS alpha.24 auto-installs npm peerDependencies by default, adds URLPattern, ReadableStreamBYOBRequest, and WebSocket globals, and ships Top-5,000 npm compatibility above 95% on both runtimes.
date: 2026-12-19
authors:
  - neotales
excerpt: "VaelJS v0.0.0-alpha.24 adds npm peerDependencies auto-install, three Web globals, an interactive REPL, and opt-in OpenTelemetry export."
---

**VaelJS `v0.0.0-alpha.24` is live.** It supersedes `v0.0.0-alpha.20` and the crates-only `v0.0.0-alpha.23`, which added cross-architecture ARM64, Alpine musl, macOS, and Windows ARM64 HTTP/2 fixes.

## npm peerDependencies and Top-5,000 compatibility

Missing npm `peerDependencies` are now auto-installed by default on `add`, `install`, and runtime `npm:` resolution. Pass `--no-peer` to opt out. The flag is rejected by `types`, `lsp`, `db`, and `tasks`.

On the Top-5,000 npm corpus (3,834 packages), `vjs` reaches **96.48% raw / 97.88% excluding native addons** (3,699 / 3,834). `vjs-lite` reaches **95.75% raw / 97.14% excluding native addons** (3,671 / 3,834).

## Web globals

Three globals join the default Web/WinterCG surface on both V8 and Lite, as documented in [Globals](/modules/globals/):

- WHATWG `URLPattern`, implemented in pure JavaScript with a Thompson NFA and Pike VM matcher. Matching does not use backtracking, so patterns do not expose ReDoS through the native regular expression engine.
- `ReadableStreamBYOBRequest`, for bring-your-own-buffer reads from WHATWG readable streams.
- The WHATWG `WebSocket` client global (RFC 6455).

## Standard library and CLI since alpha.20

The environment store moved from `vael:env` to [`vael:os/env`](/modules/vael-os-env/) in a breaking rename, which frees the `vael:env` specifier. [`vael:otel`](/modules/vael-otel/) adds an opt-in, pure-Rust OTLP/HTTP exporter for logs, traces, and metrics. Both binaries gain a first-party interactive REPL: `vjs repl` and `vjs-lite repl` (also started with no arguments on a terminal).

[`vael:exec/script`](/modules/vael-exec-script/) runs portable `.vrun` command scripts without an external shell, with 13 runner subpaths (`vael:exec/sh`, `vael:exec/bash`, `vael:exec/pwsh`, `vael:exec/powershell`, `vael:exec/cmd`, `vael:exec/python`, `vael:exec/uv`, `vael:exec/node`, `vael:exec/deno`, `vael:exec/bun`, `vael:exec/go`, `vael:exec/dotnet`, `vael:exec/ruby`). [`vael:config`](/modules/vael-config/), [`vael:log`](/modules/vael-log/), and [`vael:trace`](/modules/vael-trace/) gained follow-up ergonomics, [`vael:db`](/modules/vael-db/) gained `sql` tagged templates for its fluent builder, and [`vael:archive`](/modules/vael-archive/) added `tar.xz` and `tar.bz2` formats alongside `tar`, `tar.gz`, `tar.zst`, and `zip`.

## Release assets

The release provides eight targets: `linux-{amd64,arm64}-glibc`, `linux-{amd64,arm64}-musl`, `macos-{amd64,arm64}`, and `windows-{amd64,arm64}`. It includes 34 release assets, SBOMs, and SLSA build provenance attestations. All 18 workspace crates are published at `0.0.0-alpha.24` on crates.io.
