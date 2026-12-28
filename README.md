# Salsa

<p align="center">
  <strong>📖 Overview</strong> &nbsp;|&nbsp;
  <a href="https://linuxknows.github.io/salsa/">🌐 Website</a> &nbsp;|&nbsp;
  <a href="#screenshots">🖼️ Screenshots</a> &nbsp;|&nbsp;
  <a href="#measured-performance">⚡ Benchmarks</a> &nbsp;|&nbsp;
  <a href="#quick-install">🚀 Quick Install</a> &nbsp;|&nbsp;
  <a href="#safe-to-try-1-command-rollback">↩️ Rollback</a> &nbsp;|&nbsp;
  <a href="SALSA%20Architecture%20Breakdown.md">📐 Architecture</a> &nbsp;|&nbsp;
  <a href="PATCH_NOTES.md">📝 Patch Notes (V2.27.3)</a> &nbsp;|&nbsp;
  <a href="SUPPORT.md">🛠️ Support</a> &nbsp;|&nbsp;
  <a href="THIRD_PARTY_LICENSES.md">🔌 Third-Party</a> &nbsp;|&nbsp;
  <a href="COPYING.LESSER">⚖️ LGPL-3.0</a>
</p>

**Salsa** is a pure-Rust, zero-copy Linux audio engine that replaces PipeWire/PulseAudio with direct ALSA and BlueZ Bluetooth output, a real-time 10-band dynamic EQ, and a native Wayland Qt6 mixer — while keeping Wayland screen sharing working.

*"You can't spell Salsa without ALSA — direct hardware output, zero chunks dropped, and plenty of Dynamic EQ heat."*

### Key Features

- **Zero-Copy WaveRT Core (`lasapi-audiodg`)**: Pure Rust (`#![deny(unsafe_code)]` engine core, **zero external `crates.io` dependencies**, 0 open CodeQL alerts) streaming up to **192 kHz / 32-bit float** via sealed `memfd_create` + `eventfd` rings under `SCHED_FIFO 65` and `mlockall`.
- **Drop-In Linux App Compatibility**: Built-in PulseAudio protocol v35 server (`$XDG_RUNTIME_DIR/pulse/native`), ALSA PCM plugin, and zero-IPC hollow ABI shims (`lasapi-run`) for Steam/Proton, Wine, Discord, OBS, browsers, and DAWs — including per-app `direct_on_input` capture taps.
- **Direct ALSA & BlueZ Bluetooth Audio**: Outputs directly to kernel `/dev/snd/pcmC*D*` DACs (with automatic USB/headphone/jack hotplug priority) and `org.bluez.MediaEndpoint1` A2DP/HFP/AVRCP (**LDAC + ABR**, **aptX HD**, **aptX**, peak-capped **FDK-AAC**, and **SBC**).
- **10-Band Dynamic EQ APO & DAW MIDI Hub**: Real-time parametric/dynamic EQ (`31 Hz–16 kHz`) with AutoEQ / Oratory1990 `.txt` import, per-device EQ profiles, Bauer headphone crossfeed, soft-knee mastering limiter, and a lock-free RawMIDI / ALSA Sequencer hub.
- **Wayland ScreenCast Without PipeWire Audio**: Zero-downtime systemd socket-activated `$XDG_RUNTIME_DIR/pipewire-0` video-only broker (`DmaBuf` / `MemFd`) keeps KDE Plasma `MediaMonitor`, OBS, Discord, and browser screen sharing working while strictly rejecting PipeWire audio.
- **Native Wayland Qt6 UI & Live Debugger**: Studio mixer (`salsa`), auto-wiring `qpwgraph`-style signal topology & built-in Owner's Manual (`salsa-graph`), `LayerShellQt` system tray quick mixer (`lasapi-tray`), live Theme Studio, and 5-tab IPC/RT debugger (`salsa-debug`).

---

## Screenshots

### Main Mixer, 10-Band Dynamic EQ & Sessions (`salsa`)
![Salsa — Main Mixer & 10-Band Dynamic EQ](assets/screenshots/salsa-studio.png)

### Auto-Graph Signal Topology & Owner's Manual (`salsa-graph`)
![Salsa — Auto-Graph Topology & Owner's Manual](assets/screenshots/salsa-topology-manual.png)

<details>
<summary>More screenshots (Advanced Options, Theme Studio, Tray &amp; Live Debugger)</summary>

### Advanced Options, DSP, Hardware Analog & Diagnostics (`salsa --advanced`)
![Salsa — Advanced Options, DSP, Hardware Analog & Diagnostics](assets/screenshots/salsa-advanced-options.png)

### Custom Theme Studio — Live Interactive Preview (`salsa --theme-studio`)
![Salsa — Custom Theme Studio](assets/screenshots/salsa-custom-theme-studio.png)

### System Tray Quick Mixer (`lasapi-tray`) & About / LGPL-3.0 Viewer (`salsa --about`)
<table>
  <tr>
    <th align="center">System Tray Quick Mixer (<code>lasapi-tray</code>)</th>
    <th align="center">About &amp; LGPL-3.0 License Viewer (<code>salsa --about</code>)</th>
  </tr>
  <tr>
    <td align="center" width="42%">
      <img src="assets/screenshots/salsa-tray-quick-mixer.png" alt="Salsa — System Tray Quick Mixer" width="340" />
    </td>
    <td align="center" width="58%">
      <img src="assets/screenshots/salsa-about-license.png" alt="About Salsa — LGPL-3.0 License Viewer" width="480" />
    </td>
  </tr>
</table>

### Standalone Live Architecture & IPC Debugger (`salsa-debug`)
<table>
  <tr>
    <th align="center">Live Event Stream (<code>--tab 0</code>)</th>
    <th align="center">App &amp; Process Routing Audit (<code>--tab 1</code>)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/salsa-debugger-events.png" alt="Salsa Debugger — Live Event Stream" /></td>
    <td align="center"><img src="assets/screenshots/salsa-debugger-routing-audit.png" alt="Salsa Debugger — App & Process Routing Audit" /></td>
  </tr>
  <tr>
    <th align="center">Streams, Rings &amp; RT Timing (<code>--tab 2</code>)</th>
    <th align="center">Boundary, Configs &amp; Probes (<code>--tab 3</code>)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/salsa-debugger-streams-rt.png" alt="Salsa Debugger — Streams, Rings & RT Timing" /></td>
    <td align="center"><img src="assets/screenshots/salsa-debugger-boundary-probes.png" alt="Salsa Debugger — Boundary, Configs & Probes" /></td>
  </tr>
  <tr>
    <th align="center" colspan="2">ScreenCast Broker &amp; Live Feed (<code>--tab 4 --live-feed</code>)</th>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="assets/screenshots/salsa-debugger-screencast.png" alt="Salsa Debugger — ScreenCast Broker & Live Feed" width="760" /></td>
  </tr>
</table>

</details>

---

## Measured Performance

Measured using `lasapi-bench --sandbox` (isolated virtual `lasapi-audiodg --virtual` daemon, leaving live audio/DAC untouched; median of 3 consecutive runs) on **AMD Ryzen 7 8840HX** / **CachyOS Linux** (`SCHED_FIFO`):

| Benchmark | Path / Configuration | Measured Result | Notes |
|---|---|---:|---|
| **Stream Activation** *(cold start → ready)* | LASAPI Native (`IAudioClient_Initialize`) | **0.118 ms** | Baseline WaveRT SHM setup |
| **Stream Activation** | LASAPI Hollow ALSA Shim (`libasound.so.2`) | **0.115 ms** | Zero-IPC ABI shim |
| **Stream Activation** | LASAPI Hollow Pulse Shim (`libpulse-simple`) | **0.119 ms** | Zero-IPC ABI shim |
| **Stream Activation** | Native PA Socket (`libpulse-simple`) | **0.489 ms** | ~4.1× slower setup than native WaveRT |
| **Per-Block Commit** *(64-frame stereo `f32`)* | Salsa WaveRT Zero-Copy Ring (`memfd` atomic) | **0.047 µs** *(47 ns)* | min `0.040 µs` · 500 iters |
| **Per-Block Commit** | LASAPI Hollow Pulse Shim (`pa_simple_write`) | **0.272 µs** | Direct SHM · 100 iters |
| **Per-Block Commit** | Native PA Socket (`pa_simple_write`) | **1037.25 µs** *(1.04 ms)* | UNIX socket IPC (~22,000× slower per block) |
| **Engine Round-Trip** *(Render → 10-Band Dynamic EQ → Loopback)* | Salsa Ultra-HD (`192 kHz / 64 frames`) | **0.33 ms** | Quantum `0.33 ms` · jitter `0.6 µs` |
| **Engine Round-Trip** | Salsa Hi-Res (`192 kHz / 128 frames`) | **0.66 ms** | Quantum `0.67 ms` · jitter `0.9 µs` |
| **Engine Round-Trip** | Salsa Standard (`48 kHz / 256 frames`) | **5.32 ms** | Quantum `5.33 ms` · jitter `5.5 µs` |
| **Engine Round-Trip** | LASAPI Hollow Pulse Shim (`192 kHz / 64f`) | **0.33 ms** | `lasapi-run` zero-IPC WaveRT SHM |
| **Engine Round-Trip** | Default PulseAudio Socket (`attr = NULL`) | **42.67 ms** | Default Pulse buffering (~128× higher latency) |

> **Methodology note:** `lasapi-bench --sandbox` benchmarks the complete daemon, IPC/SHM transport, 10-band Dynamic EQ, and loopback capture pipeline against Salsa's virtual clock without disturbing active desktop audio (physical DAC/ADC hardware converter latency is separate). Run `lasapi-bench` on your own machine to reproduce these measurements, or `lasapi-bench --live` to test against your active hardware daemon.

---

## Quick Install

Download the **[V2.27.3 Release](https://github.com/Linuxknows/salsa/releases/tag/V2.27.3)** (or always grab the **[Latest Release](https://github.com/Linuxknows/salsa/releases/latest)**), unzip it, and run `./install-salsa.sh`:

```bash
curl -LO https://github.com/Linuxknows/salsa/releases/download/V2.27.3/salsa-lasapi-installer.V2.27.3.zip
unzip salsa-lasapi-installer.V2.27.3.zip
cd salsa-lasapi
./install-salsa.sh
```

Want to verify host toolchain, Qt6, and audio library readiness first without installing anything?

```bash
./install-salsa.sh --check
```

### Safe to Try (1-Command Rollback)

Salsa backs up your existing audio configuration to `~/.config/lasapi/pw_backup/` before cutover and tracks every Flatpak override it applies. You can switch back or uninstall cleanly at any time:

- **Temporarily revert audio ownership to stock PipeWire / WirePlumber** (keeps Salsa installed):
  ```bash
  lasapi-ctl disable-auto
  ```
- **Full 1-command uninstall & clean restore**:
  ```bash
  ./install-salsa.sh --uninstall
  ```
  `--uninstall` automatically:
  1. Stops, disables, and removes all Salsa systemd user units (`lasapi-pipewire.socket`, `lasapi-audiodg.service`, `lasapi-tray.service`, `lasapi-module-watcher.{service,path,timer}`).
  2. Removes `~/.local/bin/` symlinks, `.desktop` launchers, icons, and the installed license bundle.
  3. Reverts all tracked scoped Flatpak `--user` overrides (`--nosocket=pulseaudio`, `--nofilesystem=xdg-run/pipewire-0:ro`) and restores KDE Plasma OSD (`plasmaparc`) settings if modified.
  4. Runs `lasapi-ctl disable-auto` to restore backed-up configs from `~/.config/lasapi/pw_backup/` (`~/.asoundrc`, `alsoft.conf`, `environment.d`) and unmask, re-enable, and start `pipewire`, `pipewire-pulse`, and `wireplumber`.
  5. *(Optional)* If you also enabled the Arch/CachyOS ALPM trigger via `--install-pacman-hook`, remove it with `./install-salsa.sh --remove-pacman-hook`.

<details>
<summary>⚙️ What <code>./install-salsa.sh</code> does automatically</summary>

1. **Detects Host PC Hardware & Distro**: Identifies your CPU, Linux distribution (`CachyOS`/Arch `pacman`, Ubuntu/Debian `apt`/`dpkg`, Fedora/RHEL/openSUSE `dnf`/`zypper`/`rpm`), ALSA soundcards (`/proc/asound/cards`), Bluetooth A2DP devices (`org.bluez`), capture inputs, and MIDI controllers (`/dev/snd/midiC*D*`).
2. **Checks Build & GUI Prerequisites**: Verifies `cargo`, `gcc`, `g++`, `make`, `pkg-config`, `readelf`, `libz`, `alsa-lib`, `libpulse`, and `Qt6` (`qt6-base`) for `salsa-studio`, `salsa-debug`, and `lasapi-tray`.
3. **Syncs Host ELF Symbol Versions & Compiles Natively (`lasapi-autosync`)**: Extracts exact `ALSA_*` and `PULSE_*` symbol versions from host `libasound.so.2` and `libpulse.so.0` and builds the pure-Rust engine, C-ABI libraries (`liblasapi.so`, `libasound_module_pcm_lasapi.so`, 64/32-bit `pa_reconnect`), CLI tools, and hollow ABI shims (`build/shims/`).
4. **Cuts Over Audio to Salsa (`lasapi-ctl enable-auto`)**: Configures Zero-PipeWire audio isolation with the built-in `$XDG_RUNTIME_DIR/pipewire-0` video-only ScreenCast broker, `~/.asoundrc`, `~/.config/OpenAL/alsoft.conf`, `~/.config/environment.d/99-salsa-direct.conf`, native PA v35 UNIX socket, persistent `0600` `~/.config/lasapi/app_volumes.conf`, and tracked Flatpak `--user` overrides.
5. **Installs & Starts Systemd User Services & Launchers**:
   - `lasapi-pipewire.socket` & `lasapi-audiodg.service`
   - `lasapi-tray.service` (native Wayland `LayerShellQt` tray & OSD with X11/EWMH fallback)
   - `lasapi-module-watcher.path` & `.timer` (SHA-256 ABI self-healing on host library updates; optional ALPM hook via `./install-salsa.sh --install-pacman-hook`)
   - App launcher shortcuts in `~/.local/share/applications/` and commands in `~/.local/bin/`: `salsa`, `salsa-graph`, `salsa-debug`, `salsa-debug-cli`, `lasapi-ctl`, `lasapi-run`, `lasapi-bench`, `lasapi-tray`.

</details>

---

## Architecture Breakdown

Read the full 4-stage engine walkthrough, zero-copy WaveRT shared-memory ring design (`memfd_create` + `eventfd` + `PodBytes`), PA v35 server, direct BlueZ A2DP pipeline, and Zero-PipeWire Wayland ScreenCast broker details in **[SALSA Architecture Breakdown.md](SALSA%20Architecture%20Breakdown.md)** (and full release history in **[PATCH_NOTES.md](PATCH_NOTES.md)**).

<details>
<summary>📐 Preview Signal Flow &amp; Zero-PipeWire Architecture Summary</summary>

1. **Inputs & Applications (`pa_server.rs`, `build/shims/`, `~/.asoundrc`)**: Auto-routes Native LASAPI (`liblasapi.so`, bridged into virtual PA `direct_on_input` monitor taps for Discord/OBS app sound share), Native PulseAudio v35 (`$XDG_RUNTIME_DIR/pulse/native`), ALSA/OpenAL Soft clients, and zero-IPC hollow ABI shims (`lasapi-run`).
2. **WaveRT Zero-Copy Engine (`memfd_create` + `eventfd`)**: Streams up to `192,000 Hz / 32-bit Float` through sealed `32,768`-frame shared-memory rings mapped via `SCM_RIGHTS` with atomic commits (`~47 ns` measured on Ryzen 7 8840HX).
3. **Salsa APO & DAW MIDI Hub (`lasapi-audiodg`, `#![deny(unsafe_code)]`, `SCHED_FIFO 65`, `mlockall`)**: Mixes multi-rate streams into a fixed or split playback/capture master clock, applies the 10-band dynamic parametric EQ (`31 Hz–16 kHz`), Bauer headphone stereo crossfeed, and soft-knee limiter, and routes raw MIDI (`RawMIDI` / ALSA Sequencer).
4. **Hardware Endpoints & Video ScreenCast Broker (`pw_broker.rs`)**: Outputs directly to kernel `/dev/snd/pcmC*D*` DACs (with smart headphone/USB/jack hotplug priority) or `org.bluez.MediaEndpoint1` Bluetooth A2DP/HFP endpoints (**LDAC / aptX HD / aptX / AAC / SBC**), provides full-duplex loopback capture, and serves zero-downtime socket-activated `$XDG_RUNTIME_DIR/pipewire-0` strictly for Wayland ScreenCast `DmaBuf`/`MemFd` video relays while rejecting PipeWire audio.

👉 Open the full document with ASCII signal topology diagrams: **[SALSA Architecture Breakdown.md](SALSA%20Architecture%20Breakdown.md)**

</details>

---

## Useful Commands

- **Open Salsa Mixer, Device Switcher, Advanced Options, Theme Studio, or About Dialog**:
  ```bash
  salsa
  salsa --studio
  salsa --advanced
  salsa --theme-studio
  salsa --about
  ```
- **Open Automatic Signal Topology Graph (`qpwgraph` View) & Owner's Manual**:
  ```bash
  salsa-graph
  ```
- **Open Standalone Live Interaction Debugger or Run CLI Audits/Probes**:
  ```bash
  salsa-debug
  salsa-debug --tab 2
  salsa-debug --tab 4 --live-feed
  salsa-debug --export
  salsa-debug --text
  salsa-debug --snapshot
  salsa-debug --audit
  salsa-debug --export-text [output.txt]
  salsa-debug --probe --tone --midi
  salsa-debug --stream --lvl INFO
  ```
- **Inspect Engine Status, List Endpoints, or Control Devices & Per-App Streams**:
  ```bash
  lasapi-ctl status
  lasapi-ctl devices
  lasapi-ctl set-sink <device-id|auto>
  lasapi-ctl set-source <device-id|auto>
  lasapi-ctl app-volume <session_id> <0-150>
  lasapi-ctl app-mute <session_id> <0|1|toggle>
  lasapi-ctl move-app <session_id> <device-id|auto>
  ```
- **Run Automated Regression/Security Suite & Latency Benchmark**:
  ```bash
  make test
  lasapi-bench            # safe isolated virtual sandbox (default)
  lasapi-bench --live     # benchmark active hardware daemon
  ```
- **Build Locally or Package the Portable Installer Zip**:
  ```bash
  make -j"$(nproc)" all
  make dist               # creates local zip (GitHub release asset uses dots: salsa-lasapi-installer.V2.27.3.zip)
  ```

---

## Documentation & Community

- [SALSA Architecture Breakdown.md](SALSA%20Architecture%20Breakdown.md) — Full 4-stage engine walkthrough & ASCII topology
- [PATCH_NOTES.md](PATCH_NOTES.md) — Chronological changelog (`V2.27.3` and earlier; current tag in [VERSION](VERSION))
- [SUPPORT.md](SUPPORT.md) — Troubleshooting & live debugger guide
- [CONTRIBUTING.md](CONTRIBUTING.md) — Building, testing & contribution guidelines
- [SECURITY.md](SECURITY.md) — Security policy & threat model

---

## License

Copyright (C) 2026 **Linuxknows**

Salsa is licensed under the **GNU Lesser General Public License v3.0 only (`LGPL-3.0-only`)** and is distributed **WITHOUT ANY WARRANTY**:

- [COPYING.LESSER](COPYING.LESSER) — GNU Lesser General Public License v3.0 permissions
- [COPYING](COPYING) — GNU General Public License v3.0 base terms (required alongside LGPL-3.0)
- [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) — Zero external `crates.io` dependencies, dynamically linked frameworks (`Qt6` under `LGPL-3.0-only`, ALSA/Pulse/JACK), library relinking (`make all`), and optional runtime `dlopen()` codec/Wayland disclosures (`libfdk-aac`, `libldac`, `libfreeaptx`, `libsbc`, `libLayerShellQtInterface`, `libKF6WindowSystem` — never bundled or vendored)

---

## Contributors

- **Linuxknows** — Creator & Maintainer
- **Antigravity (Google DeepMind — Gemini 4 Carbon)** — AI Pair-Programming Contributor
- **Thorr1337** — Beta Tester
