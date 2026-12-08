# OpenScalers dataplane

[Sprint board](https://github.com/orgs/Openscalers-dev/projects/1) · [Architecture](https://github.com/Openscalers-dev/.github/blob/main/docs/architecture.md)

The worker agent discovers host hardware, registers with the control plane, and reports CPU, memory, and disk usage. This repo is currently named `opencompute`; it will become `openscalers-dataplane`.

## Get started

Install Git and [Go](https://go.dev/doc/install) using the version in [go.mod](go.mod), currently **1.26.8**. Docker is not needed for the current agent.

Use Terminal on macOS/Linux or PowerShell on Windows. Already cloned? Start from the repo root and skip the first two commands.

The agent sends hardware and metrics to **`https://api.openscalers.dev`**, even if you start a local CP. Configurable cluster URLs are tracked in [#11](https://github.com/Openscalers-dev/opencompute/issues/11).

```sh
git clone https://github.com/Openscalers-dev/opencompute.git
cd opencompute
go test -count=1 ./...
go run .
```

Look for successful registration and heartbeat messages. Open `http://127.0.0.1:9101/metrics` for local metrics; samples update about every five seconds. If registration fails, the agent retries while local metrics continue. Check outbound HTTPS, port 9101, and write access to your user configuration directory.

## Build for your OS

macOS requires version 12 or newer; Apple Silicon and Intel are supported. Build on the machine where you will run it.

**macOS / Linux:**

```sh
CGO_ENABLED=0 go build -o opencompute-agent .
./opencompute-agent
```

**Windows (PowerShell):**

```powershell
$env:CGO_ENABLED = "0"
go build -o opencompute-agent.exe .
.\opencompute-agent.exe
```

Run the agent natively on the host you want to measure. WSL and Docker Desktop can report their Linux VM instead of the Windows or Mac host.

## Identity and updates

| OS | Saved node identity | Disk measured |
| --- | --- | --- |
| macOS | `~/Library/Application Support/opencompute/identity.json` | `/System/Volumes/Data` |
| Linux | `~/.config/opencompute/identity.json`, or `$XDG_CONFIG_HOME/opencompute/identity.json` when set | `/` |
| Windows | `%APPDATA%\opencompute\identity.json` | `%SystemDrive%\`, normally `C:\` |

Stop with **Ctrl+C** before rebuilding and restarting. Keep the identity file to retain the node ID. To remove the agent, stop it and delete the binary; delete the identity only when you want a new node ID. There is no automatic startup service yet.

Automatic releases currently publish Linux binaries only. Mac downloads need [signing and notarization](https://github.com/Openscalers-dev/opencompute/issues/9); Windows users build from source. CI runs regression tests on Linux, Windows, and both Mac architectures.

Browser-script enrollment, Docker setup, and jobs are planned in the [MVP roadmap](https://github.com/Openscalers-dev/openscalers-control-plane/issues/1).
