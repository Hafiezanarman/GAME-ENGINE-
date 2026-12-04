# CJ7 GAME ENGINE

<p align="center">
  <strong>ENGINEERED FOR ANDROID GAMING PERFORMANCE.</strong>
</p>

<p align="center">
  <code>cj7_game_engine</code> &nbsp;·&nbsp; version 1.0.10 &nbsp;·&nbsp; Magisk 27+ &nbsp;·&nbsp; arm64-v8a
</p>

CJ7 GAME ENGINE is a Magisk module that detects when a game becomes the foreground
application and applies a **bounded, reversible performance floor** to the CPU, GPU and
TCP stack while it runs. Every value it writes is saved first and restored when the game
session ends, when thermal limits require it, or on uninstall.

It is built around one rule: **the platform stays in charge.** The module never disables
thermal throttling, never overrides OEM power policy, never kills background apps, never
touches SELinux, never injects code into game processes and never interacts with
anti-cheat systems.

---

## Table of contents

1. [Feature overview](#feature-overview)
2. [What this module does not do](#what-this-module-does-not-do)
3. [How detection works](#how-detection-works)
4. [Profiles](#profiles)
5. [Requirements](#requirements)
6. [Installation](#installation)
7. [Configuration](#configuration)
8. [WebUI](#webui)
9. [Game list and per-game profiles](#game-list-and-per-game-profiles)
10. [Logging](#logging)
11. [Restore and uninstall](#restore-and-uninstall)
12. [Building from source](#building-from-source)
13. [Verification and test status](#verification-and-test-status)
14. [Troubleshooting](#troubleshooting)
15. [Project layout](#project-layout)
16. [Security and integrity](#security-and-integrity)
17. [License](#license)

---

## Feature overview

| Engine | What it actually does | What it never does |
|---|---|---|
| **CPU** | Raises each cpufreq policy's **minimum** frequency to a configurable percentage of that policy's maximum, choosing only frequencies the kernel advertises. | Never changes governors, maximum frequencies, core affinity or online state. |
| **GPU** | Raises the **minimum** frequency on a writable Adreno (`kgsl`) or Mali (`devfreq`) node, using the node's own frequency table. | Never changes GPU maximum, governor, power level or driver settings. |
| **RAM** | Watches `MemAvailable` and PSI; reduces **this module's own** performance request under pressure. | Never kills processes, never changes LMKD, never drops caches, never writes VM sysctls. |
| **Thermal** | Read-only monitoring of thermal zones; caps or releases the profile at warm/critical thresholds. | Never writes thermal zones, never disables cooling devices, never bypasses throttling. |
| **Network** | Inspects interfaces, TCP congestion control and DNS properties; optionally sets `tcp_slow_start_after_idle=0` for the session. | No DNS hijacking, no traffic interception, no `iptables`, no latency promises. |
| **Storage** | Read-only diagnostics: storage type, free space, I/O counters. | Never formats, trims or deletes files. |
| **Display** | Reports resolution, density, refresh modes, input devices and graphics APIs; logs that refresh rate is not forced. | Never forces resolution or refresh rate, never writes to SurfaceFlinger. |
| **Process (Zygisk)** | Sets the launched game process's `nice`, I/O priority and uclamp floor. These disappear when the process exits. | No code injection, no PLT hooks, no anti-cheat interaction. |

Additional behaviour:

- **Two detection paths**: instant Zygisk events and an authoritative foreground scan that
  falls back to the kernel top-app group when `dumpsys` is slow or changes format.
- **WebUI with per-tweak switches**: a polished dark dashboard served locally, with
  engine on/off toggles, profile selection, a game watchlist editor, a "detect foreground
  app" helper, a searchable installed-app list with one-tap add and a live log view.
- **Per-game profile overrides** in a plain-text list.
- **Thermal and memory guards** that step a profile *down* automatically.
- **Crash-safe restore**: a value changed externally by the platform is left alone.
- **Structured log** with `[OK] [FAIL] [SKIP] [INFO] [NOT SUPPORTED]`.
- **BusyBox/NDK compatible**: POSIX `sh`, no bashisms, no external dependencies beyond
  standard Android tools (`getprop`, `dumpsys`, `pidof`, `awk`, `sed`, `grep`).
- **Silent and offline by default**: no telemetry, no external servers. The optional WebUI
  binds to `127.0.0.1` only, and the optional gateway ICMP probe is disabled by default.
- **Bundled BusyBox 1.38.0**: static arm64 `httpd`/CGI and `wget` applets power the Magisk
  Action WebUI without requiring a separate BusyBox installation. Its GPL source archive
  and license are included under `licenses/`.

## What this module does not do

To be unambiguous, CJ7 GAME ENGINE does **not**:

- unlock bootloader, root the device, or modify `system`/`vendor` partitions;
- disable thermal throttling, thermal HAL, `msm_thermal`, or cooling devices;
- overclock, raise voltage, or write maximum CPU/GPU frequencies;
- change SELinux mode or add SELinux rules;
- kill background applications or empty the page cache;
- inject libraries, hook methods, patch game files, or modify anti-cheat checks;
- promise FPS numbers, benchmark scores or lower ping;
- collect analytics or contact any server.

## How detection works

### 1. Zygisk early notification (optional, needs Magisk 27+)

`zygisk/arm64-v8a.so` is built against the official Zygisk API v5 using only Linux
syscalls and no libc/libc++ dependency. When Zygisk loads it into an app process, the
module:

1. reads the process name with `GetStringUTFChars` from `AppSpecializeArgs::nice_name`,
2. matches it against a conservative publisher-based pattern list **and** the packages
   added through the WebUI (`/data/adb/cj7_game_engine/games.list`, including `*`/`?`
   wildcards),
3. connects to its **root companion** over the officially supported Zygisk socket,
4. the companion applies process-scoped scheduling hints and writes an event file.

The watchlist is read at process start, so a game added in the WebUI gets the same instant
notification as a built-in publisher pattern without a reboot. If the list is not readable
in the app process, the shell foreground engine below still detects it.

The module installs **no hooks** and makes no JNI calls other than reading the process
name. It cannot read game memory or modify game code.

If Zygisk is disabled or Magisk is older than 27, the native library is skipped, the
log records `[NOT SUPPORTED]`/`[SKIP]`, and the shell engine continues to work.

### 2. Shell foreground engine (always active)

`service.sh` starts a detached daemon that:

- consumes Zygisk event files (race-free, one file per launch),
- validates the PID's command line, UID and liveness,
- performs a foreground scan via `dumpsys activity` / `dumpsys window` when needed,
- falls back to scanning `/proc/<pid>/cgroup` for the kernel **top-app** group when every
  `dumpsys` source returns no package (slow system, changed output or a permission quirk);
  a game that is merely running in the background is never treated as foreground,
- inspects `/proc/<pid>/maps` for Unity, Unreal, Cocos2d, Godot and GameMaker runtimes,
- treats a package as a game when it matches `games.list` **or** a game engine library is
  mapped into its process.

```

  Zygisk companion ──► events/ ──┐
                                 ├──► session engine ──► profile apply ──► CPU / GPU / TCP
  foreground scan ───────────────┘         │
                                           └──► state/*.sav ──► restore on exit
```

Polling adapts to the situation: about 12 s while gaming and 5 s while idle, with a
foreground scan at most every 45 s (all configurable and clamped to safe ranges).

## Profiles

| Profile | CPU floor | GPU floor | TCP tweak | Process hints |
|---|---|---|---|---|
| `balanced` | none | none | none | none |
| `performance` | 35 % of each policy max | 30 % of GPU max | `tcp_slow_start_after_idle=0` | nice −6, I/O priority BE 4, uclamp min 256 |
| `extreme` | 55 % of each policy max | 50 % of GPU max | `tcp_slow_start_after_idle=0` | nice −10, I/O priority BE 0, uclamp min 512 |

Floors are percentages **of the frequency the kernel itself reports as the policy
maximum** and are rounded to a frequency the node advertises. A floor is never a fixed MHz
value, so the same configuration is safe across different SoCs.

The effective profile is computed as:

```
requested profile
      │
      ▼
thermal cap  (normal: unchanged, warm: ≤ performance, critical: balanced)
      │
      ▼
memory cap   (normal: unchanged, high: ≤ performance, critical: balanced)
      │
      ▼
effective profile applied for this session
```

A step-down always restores the previous values before applying the lower profile, so a
floor from a higher profile can never survive into a lower one.

## Requirements

- **Device**: 64-bit ARM (`arm64-v8a` / `aarch64`).
- **Root**: Magisk **27.0 or newer** for Zygisk detection. Magisk 20.4+ can install the
  module, but without the native bridge only shell detection runs.
- **Android**: 10 (API 29) or newer. Most engines degrade to `[NOT SUPPORTED]` cleanly on
  older releases.
- **Kernel**: any kernel that exposes standard `cpufreq`/`devfreq`/`thermal` sysfs nodes.
  Exotic kernels that do not expose these nodes are supported in the sense that the module
  detects the absence, logs it and changes nothing.

Detailed device notes: [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

## Installation

1. Install Magisk 27+ and enable **Zygisk** in the Magisk app if you want early detection.
2. Download `cj7_game_engine-v1.0.10.zip` from the repository.
3. Magisk app → **Modules** → **Install from storage** → select the ZIP.
4. Reboot.
5. Open the WebUI: tap **Action** on the module card (Magisk starts a local server on
   `127.0.0.1` and opens your browser), or open the module page in KernelSU, APatch or
   MMRL. If no browser opens, run `su -c 'sh /data/adb/modules/cj7_game_engine/action.sh'`
   and open the printed address. Stop it with `action.sh stop`.
6. Verify the log after the first boot:

```sh
su -c 'tail -n 40 /data/local/tmp/cj7_game_engine.log'
```

Expected lines include the device/CPU/GPU report, `daemon ready`, and
`zygisk: available` (or a clean `[SKIP]`/`[NOT SUPPORTED]` message).

Step-by-step guide with troubleshooting: [docs/INSTALL.md](docs/INSTALL.md).

## Configuration

The shipped defaults live in `config/config.ini`. On first install they are copied to:

```
/data/adb/cj7_game_engine/config.ini
```

That copy survives module upgrades. Edit it with any root text editor; changes are read
when the next game session starts (daemon-only settings are re-read periodically).

### Core keys

| Key | Default | Description |
|---|---|---|
| `gaming_profile` | `balanced` | `balanced`, `performance` or `extreme`. |
| `zygisk_enabled` | `true` | Use the Zygisk early-notification bridge. |
| `cpu_engine_enabled` | `true` | Enable the CPU minimum-frequency floor. |
| `gpu_engine_enabled` | `true` | Enable the GPU minimum-frequency floor. |
| `ram_engine_enabled` | `true` | Enable the memory-pressure guard. |
| `network_engine_enabled` | `true` | Enable network inspection and the reversible TCP tweak. |
| `thermal_engine_enabled` | `true` | Enable read-only thermal capping. |
| `storage_engine_enabled` | `true` | Enable storage diagnostics. |
| `display_engine_enabled` | `true` | Enable display diagnostics. |
| `logging_enabled` | `true` | Write the diagnostic log. |

### Tuning keys

| Key | Default | Range | Description |
|---|---|---|---|
| `log_max_kb` | `256` | 64–4096 | Rotate the log to `.1` above this size. |
| `active_poll_interval` | `12` | 5–120 | Seconds between checks while gaming. |
| `idle_poll_interval` | `5` | 2–60 | Seconds between checks while idle. |
| `idle_scan_interval` | `45` | 20–300 | Minimum seconds between foreground scans. |
| `thermal_warn_celsius` | `60` | 35–95 | Warm threshold. |
| `thermal_critical_celsius` | `75` | 40–110 | Critical threshold (kept above warn). |
| `cpu_performance_percent` | `35` | 5–90 | CPU floor for `performance`. |
| `cpu_extreme_percent` | `55` | 5–95 | CPU floor for `extreme`. |
| `gpu_performance_percent` | `30` | 5–90 | GPU floor for `performance`. |
| `gpu_extreme_percent` | `50` | 5–95 | GPU floor for `extreme`. |
| `network_tcp_tuning` | `true` | bool | Allow the reversible TCP tweak. |
| `network_latency_check` | `false` | bool | Optional gateway ICMP probe during long sessions (diagnostics only; off by default). |
| `ram_pressure_guard` | `true` | bool | Allow memory pressure to cap the profile. |
| `hardware_report` | `true` | bool | Write `state/hardware.env` at boot. |

Invalid values are clamped or replaced by defaults; a malformed configuration can never
produce an out-of-range write.

The module also writes a small read-only identity to properties
(`ro.cj7.engine.version`). No Android performance property is modified.

## WebUI

The module ships a self-contained WebUI in `webroot/`. It has four tabs:

| Tab | What it controls |
|---|---|
| **Tuning** | Profile (`balanced` / `performance` / `extreme`), every engine on/off switch, and the optional tuning switches. |
| **Games** | Add a package or wildcard, choose a per-game profile, and remove entries from the watchlist. **Detect foreground app** fills the package of the app in front, and tapping the package field suggests installed third-party apps. |
| **Logs** | Tail the last 300 log lines and copy them. |
| **About** | The module's design limits and the transport currently in use. |

It is dark purple with liquid-glass panels, uses no external fonts, scripts or analytics,
and works offline.

### How it opens

- **KernelSU, APatch, MMRL, WebUI-X**: the manager serves `webroot/` and injects its root
  bridge; the page calls `common/webui_api.sh` with fixed commands.
- **Magisk**: tap the module's **Action** button. `action.sh` uses the bundled BusyBox
  (or a manager-provided build if the bundled copy is unavailable), starts `httpd` bound
  to **`127.0.0.1` only** on the first free port between
  8123 and 8133, and opens the page. Use `sh action.sh stop` to stop it.
- **Manual**: `su -c 'sh /data/adb/modules/cj7_game_engine/action.sh'` prints the URL.

### API safety

`common/webui_api.sh` is allowlist-only:

- fixed command names (`ping`, `status`, `get_config`, `set_config`, `get_games`,
  `add_game`, `remove_game`, `tail_log`);
- configuration keys are checked against an explicit list and values against
  `true`/`false` or the three profiles;
- package names are limited to `[A-Za-z0-9._*?]`, at most 190 characters, and must contain
  a dot and at least one literal character;
- no value is ever evaluated as a shell expression;
- config and game-list writes go to a temporary file and are renamed into place;
- CGI accepts only the `%3F` encoding needed for the documented `?` package wildcard,
  rejects other percent-encoded parameters, caps request size, and returns JSON only.

The HTTP listener is never exposed to the LAN. The page polls status every 20 seconds and
writes configuration only when a switch is tapped.

## Game list and per-game profiles

The authoritative list is `/data/adb/cj7_game_engine/games.list` (installed from
`config/games.list`). One entry per line:

```text
com.example.game                 # package
com.example.publisher.*          # wildcard
com.example.game|extreme         # per-game profile
com.example.casual|balanced|notes are ignored after the second |
```

Rules:

- `#` starts a comment.
- `*` matches any sequence, `?` matches one character (POSIX shell patterns).
- A per-game profile overrides `gaming_profile` for that package.
- A package is also treated as a game when a known game-engine library is mapped into the
  process, even if it is not listed.
- Zygisk uses a separate built-in publisher heuristic for instant notification; the shell
  list remains authoritative for sessions, engines and per-game overrides.

## Logging

Default log: `/data/local/tmp/cj7_game_engine.log` (rotated to `.1` when large).

Status vocabulary is exactly:

```
[OK]             applied, detected or completed successfully
[FAIL]           an operation was attempted and failed
[SKIP]           deliberately not done (disabled, unnecessary, stale, externally changed)
[INFO]           diagnostic information
[NOT SUPPORTED]  the kernel/device does not expose the required interface
```

The log includes device model, Android release/API, kernel, CPU model/topology/governors,
GPU vendor/model/nodes, memory, thermal zones, Magisk/Zygisk status, profile decisions,
thermal changes, every applied and restored value, and the reason for each session
transition. A full hardware snapshot is stored in
`/data/adb/cj7_game_engine/state/hardware.env`.

## Restore and uninstall

Restoration is value-aware:

- every write stores `path|original|written` in `state/*.sav`;
- on session end, thermal downgrade or uninstall the original value is written back
  **only if the current value is still the one this module wrote**;
- if the kernel, thermal HAL or an OEM daemon changed the node in the meantime, the
  platform value is respected and the entry is discarded;
- boot clears stale entries, because the kernel resets these nodes on reboot.

Uninstall via Magisk app → Modules → remove, or flash the module ZIP and use the
uninstall option. The uninstaller stops the daemon, restores values, and removes
`/data/adb/cj7_game_engine`. The log file is kept for reference.

## Building from source

The native bridge requires only `clang` (no NDK, no libc):

```sh
./zygisk/build-native.sh          # builds zygisk/arm64-v8a.so and verifies it
./build.sh                        # builds dist/cj7_game_engine-v1.0.10.zip + sha256
```

An NDK path is also provided (`zygisk/src/Android.mk`, `Application.mk`). The canonical
build is the freestanding one because the resulting ELF has **no `DT_NEEDED` entries** and
can therefore be ABI-tested on a Linux host with `dlopen`.

Run the full verification suite:

```sh
sh tests/validate.sh
```

## Verification and test status

The following were **actually executed** in this workspace (Ubuntu 24.04 aarch64,
clang 18), not simulated:

- `sh -n` on every shell script — passed.
- Native build — AArch64 ELF, no `DT_NEEDED`, no undefined functions, both Zygisk exports.
- Host `dlopen`/ABI harness — 33 checks, 0 failures (registration, JNI name path, package
  matching including WebUI watchlist entries, companion protocol, events, log, old-Magisk
  fallback, profile selection).
- Shell engine suite against synthetic sysfs/procfs — 169 checks, 0 failures
  (config, save/restore, external-change safety, CPU, GPU, thermal, RAM, network, game
  detection across Android 10-15 `dumpsys` shapes, top-app fallback, multi-process
  selection, profiles, logger, daemon lifecycle, WebUI backend/CGI, install/uninstall).
- Release validator — 29 checks, 0 failures (syntax, native build, ZIP, structure,
  permissions, WebUI assets and JavaScript syntax, end-to-end shell suite).
- A real `busybox httpd` was started on `127.0.0.1` against `webroot/`, then `status`,
  `get_config` and `add_game` were exercised over HTTP and returned the expected JSON.
- ZIP integrity, required entries, executable permissions, module identity — passed.

**Not executable here:** booting a real Android device, Magisk's Zygisk loader, real
thermal throttling and real game sessions. Those are documented as on-device checks in
[docs/TEST_REPORT.md](docs/TEST_REPORT.md), with the expected observations. No claim is
made that they were run on this machine.

## Troubleshooting

| Symptom | Check |
|---|---|
| No log file | Is the module enabled in Magisk? `ls /data/adb/modules/cj7_game_engine`; `tail /data/local/tmp/cj7_game_engine.log`. |
| `zygisk: [NOT SUPPORTED]` | Magisk < 27 or Zygisk disabled. Shell detection still works. |
| Game session not detected | Add the package to `games.list`; check `dumpsys activity activities` shows it as resumed. |
| `[SKIP]` on CPU floor | Kernel exposes no writable `scaling_min_freq`, or the floor was already satisfied. |
| Profile stays `balanced` | Thermal ≥ 75 °C or `MemAvailable` < 4 %; see the `thermal:`/`memory:` log lines. |
| Values not restored | Check for `[SKIP] restore … value changed externally`; the platform deliberately wins. |
| Daemon not running | `cat /data/adb/cj7_game_engine/run/daemon.lock/pid`; `kill -0 <pid>`; reboot. |
| WebUI shows "no root bridge" | Open it from a supported manager, or use the module Action button instead of a plain browser. |
| Action button prints no URL | `sh /data/adb/modules/cj7_game_engine/action.sh` and read its output; the package includes BusyBox with `httpd` and `wget`. |
| WebUI changes do not apply | Some keys are read when the next session starts; check the log for `webui: set …` and the active profile. |

## Project layout

```
CJ7-GAME-ENGINE/
├── META-INF/com/google/android/   installer entry points
├── module.prop                    module identity
├── customize.sh                   install-time validation and defaults
├── action.sh                      Magisk Action button: local WebUI server
├── post-fs-data.sh                early boot state preparation
├── service.sh                     game session daemon
├── uninstall.sh                   restore + cleanup
├── system/system.prop             identity properties only
├── common/                        functions, logger, hardware, engines, profiles, WebUI API
├── config/                        default config.ini and games.list
├── webroot/                       WebUI: index.html, style.css, app.js, cgi-bin/api
├── zygisk/
│   ├── arm64-v8a.so               compiled Zygisk bridge
│   ├── build-native.sh            freestanding build + ELF verification
│   └── src/                       module.cpp, official zygisk.hpp, JNI shim
├── tests/                         native harness, shell suite, validator
├── docs/                          install, compatibility, test report
├── build.sh                       release ZIP + checksums
└── dist/                          release artifacts
```

## Security and integrity

- The daemon opens no listening sockets; the Zygisk companion uses the socket provided by
  Magisk. The WebUI's optional local server binds to `127.0.0.1` only and is started only by
  the Action button. With `network_latency_check=true` a diagnostic ICMP probe is sent to
  the default gateway (or 1.1.1.1 when no gateway is found); it is off by default.
- The WebUI backend accepts fixed commands and allowlisted keys only. It does not evaluate
  a caller-supplied shell expression, rejects percent-encoded CGI parameters, and writes
  configuration through a temporary file and rename.
- No `su` shell, no world-writable files, no SELinux changes, no `setenforce`.
- The companion validates every field (PID, UID range, package characters, protocol
  marker, request size) before writing anything.
- Zygisk itself is detectable by some competitive games. This module does not hide Zygisk,
  spoof device state or interfere with integrity checks. Use it with games whose terms
  allow rooted devices.

## License

Module code: MIT — see [LICENSE](LICENSE).

`zygisk/src/zygisk.hpp` is the official public Zygisk API header by John Wu
(“topjohnwu”), used unmodified under its permissive ISC-style license.

---

<p align="center"><strong>CJ7 GAME ENGINE</strong><br>
ENGINEERED FOR ANDROID GAMING PERFORMANCE.</p>
