<a id="readme-top"></a>

<p align="center">
  <img src="docs/img/thanatos-banner.png" alt="Thanatos Banner" width="240" style="border-radius:16px; box-shadow:0 8px 28px rgba(0,0,0,.35)"/>
</p>

<h1 align="center">Thanatos <small style="font-weight:400"></small></h1>

<p align="center">
  <em><strong>Thanatos</strong> is a user-space <u>Ragnarok Online protocol terminator / emulator</u>.<br/>
  Inspired by the Perl “Poseidon”, now re-engineered in modern <b>C++20</b> with an async, testable core.</em>
</p>

<p align="center">
  <sub>
    ユーザ空間で動作する RO プロトコル終端エミュレータ。Perl 製「Poseidon」を継承し、C++20 で再設計・再実装。
  </sub>
</p>

<p align="center">
  <a href="#-features"><img src="https://img.shields.io/badge/Engine-C%2B%2B20-5b8def?logo=c%2B%2B&labelColor=1b1f24"></a>
  <a href="#-quickstart"><img src="https://img.shields.io/badge/Quickstart-3min-ff77aa?labelColor=1b1f24"></a>
  <a href="#-architecture"><img src="https://img.shields.io/badge/Architecture-Layered-8b949e?labelColor=1b1f24"></a>
  <a href="#-license"><img src="https://img.shields.io/badge/License-MIT-ffd400?labelColor=1b1f24"></a>
</p>

<p align="center">
  <img src="docs/img/openkore.png" height="90" alt="OpenKore"/>
  &nbsp;&nbsp;&nbsp;
  <img src="docs/img/arkansoftware.png" height="90" alt="Arkan Software"/>
</p>

<p align="center" class="muted">
  <strong>Thanatos</strong> sits in front of the official <em>Ragnarok Online</em> client,
  terminating the <span class="sc">Login / Char / Map</span> handshake in user space.
  The official client connects to it in place of the live <code>login/char/map</code> servers.
  It services anti-cheat liveness (e.g., <abbr title="nProtect">GameGuard</abbr> / HackShield) locally,
  capturing the client’s genuine <em>challenge/response</em> and exposing a compact
  <span class="chip">Query&nbsp;Server</span> endpoint to <strong>OpenKore</strong>.
  In practice, <strong>Thanatos</strong> produces the exact artifacts the server expects,
  and OpenKore uses them to answer the official backend faithfully.
</p>

> ⚠️ **For Research/Education Only** — Do not use on third-party servers or in commercial environments.

<p align="center">
  <img src="docs/img/thanatos.png" alt="Thanatos" height="260" style="border-radius:12px; box-shadow:0 6px 22px rgba(0,0,0,.35)"/>
</p>

<p align="center">
  <img src="docs/badges/protocol-terminator.svg" alt="Protocol Terminator" height="22">&nbsp;
  <img src="docs/badges/gameguard-heartbeat.svg" alt="GameGuard Heartbeat" height="22">&nbsp;
  <img src="docs/badges/openkore-query-server.svg" alt="OpenKore Query Server" height="22">&nbsp;
  <img src="docs/badges/pluggable-seed-checksum.svg" alt="Pluggable Seed/Checksum" height="22">
</p>

## Concept

- 🎮 **GameGuard handshake & heartbeats**: seed/nonce, challenge/response, rolling checksums, timers.
- 🔌 **Protocol terminator**: minimal Login/Char/Map phases with size/opcode validation.
- 🤝 **OpenKore bridge (planned)**: normalized RO stream → OpenKore, inject replies back.
- 🧱 **Safety‑first codec**: LE primitives, bounds checks, opcode registry.
- 🧼 **Layered design** with application ports and infrastructure adapters. See [Architecture](#-architecture).

---

## 🧭 Quickstart

**Prerequisites (Windows):**
- Windows 10/11, PowerShell, Git, CMake ≥ 3.26
- Visual Studio 2022 (Desktop development with C++)
- You may need: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (first run).

**Prerequisites (Linux):**
- Supported distributions: Arch Linux, Ubuntu/Debian, Fedora/RHEL/CentOS, openSUSE
- CMake ≥ 3.26, Git, build tools (gcc/g++/make)
- Root access (for package installation)

### 1) Set up dependencies (first time only)
Run the commands from the repository root. The setup scripts prepare **vcpkg**.

**Windows:**
```powershell
./scripts/windows/setup-vcpkg.ps1 -Dir (Join-Path $PWD '.vcpkg')
```

**Linux:**
```bash
chmod +x ./scripts/linux/setup-vcpkg.sh
./scripts/linux/setup-vcpkg.sh
```

### 2) Build (Release recommended)

**Windows:**
Default is Release/x86/static linking. Adjust flags as needed.
```powershell
./scripts/windows/build-static.ps1
# Build 64-bit
./scripts/windows/build-static.ps1 -Arch x64
# Debug build
./scripts/windows/build-static.ps1 -Config Debug
```

**Linux:**
Default is Release. Adjust flags as needed.
```bash
chmod +x ./scripts/linux/build-linux.sh
./scripts/linux/build-linux.sh
# Debug build
./scripts/linux/build-linux.sh --debug
# Custom build directory
./scripts/linux/build-linux.sh --build-dir custom-build
```

### 3) Configure
Edit [`config/thanatos.toml`](config/thanatos.toml) to set listener addresses and ports. Start with the loopback address (`127.0.0.1`) shown in the [annotated example](#configuration-example).
If your client is hard‑wired to official domains, prepare an **address replacer** (build‑dependent).

### 4) Run

**Windows:**
```powershell
# Default x86 Release build
./build/Win32/Release-static/Release/Thanatos.exe
# x64 Release build
./build/x64/Release-static/Release/Thanatos.exe
```

**Linux:**
```bash
./build/Thanatos
```

### 5) Verify
- Client connects and **enters the map**.
- The client stays connected for **at least two minutes**.
- Console shows periodic **health/heartbeat** logs.

---

## ✨ Features

- **GameGuard**: client‑side anti‑cheat emulation keeps the client “healthy”.
- **Phase machines**: strict order — Handshake → Auth → Redirect → Map Enter.
- **SessionRegistry** with **PhaseSignal** for cross‑phase lifecycle tracing.
- **Tests** cover TCP client behavior with GoogleTest and CTest.

---

## 🧱 Architecture

```mermaid
flowchart LR
  BOOT["Bootstrap · Main"]

  subgraph Interface["Interface"]
    RS[RagnarokServer]
    LHD[LoginHandler]
    LFL[LoginFlow]
    CHD[CharHandler]
    CFL[CharFlow]
    QS[QueryServer]
    PROTO["protocol/Codec · Opcodes · Coords"]
    MODEL["model/PhaseSignal · SpawnTable"]
    DTO["dto/* · mappers/*"]
  end

  subgraph Application["Application"]
    SREG[State · SessionRegistry]
    SVC[Service · GameGuardBridge]
    PORTS["Ports · net/crypto/query"]
  end

  subgraph Infrastructure["Infrastructure"]
    CFG[Config]
    LOG[Logger]
    NET[AsioTcpServer]
    CLIENT[AsioTcpClient]
    PRES[Presentation · StartupSummary]
  end

  subgraph Shared["Shared"]
    SH[Utils · Hex · Terminal · BuildInfo]
  end

  BOOT --> RS
  BOOT --> CFG
  BOOT --> PRES
  RS --> LHD --> LFL
  RS --> CHD --> CFL
  RS --> QS
  RS --> SREG
  RS --> SVC
  RS --> NET
  CFL --> PROTO
  CFL --> MODEL
  CFL --> DTO
  QS --> PORTS
  NET --> PORTS
  CLIENT --> LOG
  SVC --> PORTS
  SVC --> PROTO
  SVC --> LOG
  CFG --> SH
```

Each arrow points from a component to one of its dependencies. The layers are
an organizational guide. For example, `GameGuardBridge` uses the Ragnarok codec
and infrastructure logging directly.

---

## 🕹️ Flow

### 👣 What you actually do

1. Configure `thanatos.toml` and launch **Thanatos**.
2. Point the RO client to **Thanatos** (Login/Char/Map). Address replacement is fine.
3. Start the game and **log in with any credentials** (no validation).
4. Enter the initial map at the spawn point selected by the character flow.
5. Once stable, the client’s **heartbeat/health packets** are **mirrored/forwarded to the Query Server** endpoint.

### 🔧 Behind the scenes

- Thanatos minimally implements Login/Char/Map to keep the client **healthy**.
- It **skips real authentication** (accepts any ID/PW) and fast-paths to **enter-map**.
- After entering the map, it maintains **heartbeats/rolling checksums** (GameGuard-style) with timers to avoid disconnects.
- Once stabilized, the **health/heartbeat stream** is **non-invasively duplicated** to the **Query Server** so external tools can subscribe without touching the live game socket.
- The Query Server is **one-way (server → query clients)**, ensuring safe observation.

---

## ⚙️ Requirements

| Item | Details |
| --- | --- |
| OS | Windows 10/11, Linux (Arch/Ubuntu/Fedora/openSUSE) |
| Toolchain | Visual Studio 2022 / MSVC Build Tools 2022 / GCC/Clang |
| Build | CMake ≥ 3.26 · vcpkg (manifest) · Ninja |
| Deps | `spdlog`, `tomlplusplus`, `boost-asio`, `boost-system`, `gtest` |

---

<a id="configuration-example"></a>

## 🛠️ thanatos.toml — Annotated Example

The example includes the `[net]` and `[log]` sections shipped in the configuration
file. The current configuration loader skips both sections.

```toml
[app]
service_name = "Thanatos"

# Semantic version of your build
version      = "0.1.4"

# Verbose checks and extra diagnostics (disable in production)
debug        = false

[thanatos]
# Host/interface for RO login/char listeners (IPv4/IPv6 accepted)
ro_host = "127.0.0.1"

# Login ports (ordered). Thanatos tries each set index in lockstep.
login_ports = [6900, 6901, 6902]

# Char ports, paired with login and query ports by index.
char_ports  = [6121, 6122, 6123]

[protocol]
# Packet size limit in bytes (4 MiB). Parsed and currently unused.
max_packet = 4_194_304

[query]
# Host/interface for the Query Server listener
host = "127.0.0.1"

# Query ports, paired by index. The shortest list determines the number of port sets.
ports = [24395, 24396, 24397]

# Query buffer limit in bytes (1 MiB). Parsed and currently unused.
max_buf = 1_048_576

[net]
# Max queued writes per socket (protects memory pressure)
max_write_queue = 1024

# Disable Nagle to reduce latency
tcp_nodelay = true

# Keep TCP alive to detect dead peers
tcp_keepalive = true

[log]
# Log level: trace|debug|info|warn|error
level = "info"

# Write logs to file (false = console only)
to_file = false

# Log file path (used when to_file = true)
file = "logs/thanatos.log"

# Keep up to N rotated files
max_files = 3

# Rotate when file exceeds this size (bytes)
max_size_bytes = 2_097_152
```

---

## ⚡ Scripts

### Thanatos Orchestrator CLI (Python)

The Thanatos Orchestrator CLI requires Python 3.10 or newer. It launches and supervises multiple Thanatos instances in parallel, with automatic port allocation and live status.

**Usage example**

```bash
cd scripts/thanatos-orchestrator-cli
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m thanatos_orchestrator \
  --config /absolute/path/to/thanatos.toml \
  --bin /absolute/path/to/Thanatos \
  --delay-ms 250
```

See [`scripts/thanatos-orchestrator-cli/INSTALL.md`](scripts/thanatos-orchestrator-cli/INSTALL.md) for full setup and usage instructions.

### Run tests

See the [Quickstart](#-quickstart) for dependency setup and build commands.

**Windows**

Run these commands from the repository root in the PowerShell session where you set up vcpkg.
The [test script](scripts/windows/run-tests.ps1) currently resolves the source directory to `scripts/`.

```powershell
cmake -S . -B build-tests -G 'Visual Studio 17 2022' -A Win32 -DBUILD_TESTING=ON `
  "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" `
  -DVCPKG_TARGET_TRIPLET=x86-windows
cmake --build build-tests --config Release
ctest --test-dir build-tests -C Release --output-on-failure
```

**Linux**

```bash
ctest --test-dir build --output-on-failure
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 📜 License

Released under the [MIT License](LICENSE).

---

<h2 id="thanks">🙌 Thanks</h2>

<img
  src="docs/img/ro_thanatos.webp"
  alt="Thanatos (Ragnarok Online)"
  width="220"
  align="right"
  style="margin:0 0 8px 24px; filter:drop-shadow(0 8px 24px rgba(0,0,0,.35));"
/>

<ul>
  <li><a href="https://github.com/OpenKore/openkore">OpenKore</a> community</li>
</ul>

<div style="clear: both;"></div>
