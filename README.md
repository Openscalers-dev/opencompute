# OpenScalers dataplane

[Shared sprint board](https://github.com/orgs/Openscalers-dev/projects/1) · [Architecture](https://github.com/Openscalers-dev/.github/blob/main/docs/architecture.md)

The worker agent discovers host hardware, registers with the control plane, and reports CPU, memory, and disk usage. It runs on Linux, Windows, and macOS. This repository is currently named `opencompute`; it will become `openscalers-dataplane`.

## Get started

Install the Go toolchain listed in [go.mod](go.mod), currently **1.26.8**, then run these commands from the repository root:

Registration and heartbeats currently go to the hardcoded `https://api.openscalers.dev`. [#11](https://github.com/Openscalers-dev/opencompute/issues/11) adds configurable cluster URLs.

```sh
go mod download
go test ./...
go run .
```

The local metrics endpoint is `http://127.0.0.1:9101/metrics`.

Stop the agent with **Ctrl+C**. Its node ID is saved in your OS user configuration directory under `opencompute/identity.json`; keep that file when updating so the machine retains its identity.

## macOS

macOS 12 or newer is required. Apple Silicon and Intel builds are supported. To install a source build:

```sh
mkdir -p "$HOME/.local/bin"
CGO_ENABLED=0 go build -o "$HOME/.local/bin/opencompute-agent" .
"$HOME/.local/bin/opencompute-agent"
```

The agent needs outbound HTTPS, a free local port 9101, and write access to your user configuration directory. On macOS, identity is stored at `~/Library/Application Support/opencompute/identity.json`; disk metrics use `/System/Volumes/Data`.

To update, stop the agent, rebuild, and restart. To remove it, delete the installed binary; remove the identity file only when you want a new node ID. Downloadable Mac releases require [signing and notarization](https://github.com/Openscalers-dev/opencompute/issues/9), which is required for the MVP. Current automatic releases publish Linux binaries.

## How it fits

The agent sends registration and metrics to the [control plane](https://github.com/Openscalers-dev/openscalers-control-plane), which stores them in PostgreSQL. Browser-script enrollment, Docker setup, and job execution are planned in the [MVP roadmap](https://github.com/Openscalers-dev/openscalers-control-plane/issues/1).

CI runs the regression suite on Linux, Windows, Apple Silicon macOS, and Intel macOS. Keep platform-specific changes behind the appropriate build tags and test existing behavior alongside new work.
