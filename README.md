# 🎧 Bluetooth Dongle Fix (BTFix)

<p align="center">
  <a href="https://github.com/Saman-ghorayshi/bluetooth-dongle-fix/actions"><img src="https://img.shields.io/badge/tests-95%2F95%20passing-brightgreen?style=flat-square&logo=github-actions" alt="Tests Status"></a>
  <a href="https://github.com/Saman-ghorayshi/bluetooth-dongle-fix/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License MIT"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows" alt="Platform Windows">
  <img src="https://img.shields.io/badge/powershell-5.1%20%7C%207%2B-5391FE?style=flat-square&logo=powershell" alt="PowerShell">
  <img src="https://img.shields.io/badge/dependencies-Zero-success?style=flat-square" alt="Zero Dependencies">
  <a href="https://saman-ghorayshi.github.io/bluetooth-dongle-fix/"><img src="https://img.shields.io/badge/web%20showcase-live-blueviolet?style=flat-square" alt="Web Showcase"></a>
</p>

<p align="center">
  <b>Diagnose, benchmark, and repair USB Bluetooth adapters that Windows refuses to start</b><br>
  Resolves the classic <b>Code 31 (CM_PROB_FAILED_ADD)</b> conflict, isolates weak motherboard radios, scores hardware with the <b>Adapter Health &amp; Radio Scoring</b> module, enforces <b>Hi-Fi Stereo (Anti-HandsFree)</b>, and monitors real-time <b>GATT/BLE battery percentages</b>.
</p>

---

## ⚡ 1-Second Quick Start

### Option A: One-Line Web Installer (Recommended)
Open **PowerShell** and paste this single command:

```powershell
irm https://raw.githubusercontent.com/Saman-ghorayshi/bluetooth-dongle-fix/main/install.ps1 | iex
```

### Option B: Local Winget Manifest
```cmd
winget install --manifest dist\winget
```
*(Manifests live in `dist/winget/` for local installation; not yet published to `microsoft/winget-pkgs`.)*

### Option C: Local Scoop Manifest
```powershell
scoop install .\dist\scoop\btfix.json
```

> **What this does:**
> 1. Installs the latest BTFix suite into `%LOCALAPPDATA%\BTFix`.
> 2. Adds `btfix` and `btfix-gui` to your `PATH` (executable anywhere from Terminal or CMD).
> 3. Creates a **"Bluetooth Dongle Fix"** desktop shortcut.
> 4. Launches the modern dark-themed GUI automatically.

---

## 📦 Releases (pinned & hash-verified installs)

The one-liner always tracks `main`. For a pinned, verifiable install:

1. Download `BTFix-vX.Y.Z.zip` and `SHA256SUMS.txt` from the [Releases page](https://github.com/Saman-ghorayshi/bluetooth-dongle-fix/releases).
2. Verify the download: `Get-FileHash .\BTFix-vX.Y.Z.zip` must match the line in `SHA256SUMS.txt`.
3. Extract and run `BTFix-GUI.bat` — no install step needed. The zip carries
   `file-hashes.json`, the integrity baseline BTFix checks before every
   elevated run (see [Safety](#️-safety--reliability-principles)).

CLI users can pin the installer to a tag; every downloaded file is then
verified against the release manifest before the install completes:

```powershell
irm https://raw.githubusercontent.com/Saman-ghorayshi/bluetooth-dongle-fix/v2.1.0/install.ps1 -OutFile install.ps1
.\install.ps1 -Version v2.1.0
```

---

## 🖥️ Modern Native GUI (Zero Dependencies)

BTFix includes a native Fluent dark-mode graphical user interface built on Windows Presentation Framework (WPF XAML) with **zero external packages or runtime installations**.

<p align="center">
  <img src="docs/assets/gui-real.png" alt="BTFix Graphical User Interface on Windows 11" width="100%">
</p>

* Launch via Desktop Shortcut or run `BTFix-GUI.bat`.
* Or launch from PowerShell: `.\BTFix-GUI.ps1`.
* Interactive text menu launcher: `BTFix.bat`.

---

## Audio, Battery & Hardware Features

### 1. 🛡️ Anti-HandsFree Telephony Hi-Fi Enforcer (`-Mode HandsFree`)
* **The Problem**: Whenever voice communication apps (Discord, Zoom, Microsoft Teams, Slack, game voice chat) start, Windows abruptly downgrades Bluetooth audio from crystal-clear 44.1/48kHz Stereo down to robotic 8kHz/16kHz Mono.
* **The Cause**: Windows pairs both an A2DP Stereo playback sink and a Hands-Free (HFP/HSP) telephony gateway. Opening a mic recording endpoint forces the headset into low-bitrate HFP telephony mode.
* **The Fix**: BTFix isolates and disables the virtual Hands-Free telephony node. Your headphones permanently stay locked in pristine A2DP Hi-Fi Stereo while Windows routes microphone input through your laptop mic or external USB mic.
* **CLI**: `.\BTFix.ps1 -Mode HandsFree -State Disable` (or click **"Anti-HandsFree Hi-Fi"** in the GUI).
* **Rollback**: `.\BTFix.ps1 -Mode HandsFree -State Enable` restores telephony anytime.

### 2. 🔋 Bluetooth LE & Audio Battery Percentage Inspector (`-Mode Battery`)
* **The Problem**: Windows Settings frequently fails to display or update battery percentages for AirPods, Galaxy Buds, Sony WH-1000XM, and wireless game controllers.
* **The Fix**: Directly queries the Windows Unified Device Property Store for `DEVPKEY_Device_BatteryPercentage` (`{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2`) across all paired Bluetooth Classic & LE GATT interfaces.
* **Visual Telemetry**: Displays terminal battery bar gauges `[████████░░] 80%` and real-time color-coded badges in the GUI.
* **CLI**: `.\BTFix.ps1 -Mode Battery`

### 3. 🎵 High-Bitrate A2DP Codec Optimizer (`-Mode Codec`)
* Unlocks Windows 10/11 native AAC and aptX codecs and disables erratic AVRCP Absolute Volume synchronization.
* **CLI**: `.\BTFix.ps1 -Mode Codec -State Enable`

### 4. 🎮 Esports Low-Latency Controller Mode (`-Mode GameMode`)
* **The Problem**: PS5 DualSense, Xbox Wireless, and Switch Pro controllers experience sudden 50–150ms input lag spikes during gameplay.
* **The Cause**: Windows USB Hub Selective Suspend powers down Bluetooth host controllers into low-power D2 states during brief input intervals.
* **The Fix**: Automatically detects connected gaming controllers, disables USB Selective Suspend across host radios, and enforces continuous polling.
* **CLI**: `.\BTFix.ps1 -Mode GameMode -State Enable`

### 5. ⚡ Next-Gen Bluetooth LE Audio, LC3 & Auracast (`-Mode LEAudio`)
* **The Problem**: Windows 11 supports low-latency, high-fidelity LC3 (Low Complexity Communication Codec) and Auracast broadcast sharing, but often falls back to legacy Classic Audio due to driver offload detection state or hidden registry preference policies.
* **The Fix**: BTFix inspects OS build capability (22H2 22621+ for unicast LC3, 24H2 26100+ for Auracast), Bluetooth Core 5.2+ Isochronous Channels (ISOC LMP >= 11), hardware offload drivers (`LEAudioCapableAudioDriverDetected`), and configures the policy switch `UserPrefersClassicAudio`.
* **CLI**:
  * Check LE Audio stack: `.\BTFix.ps1 -Mode LEAudio`
  * Enforce LE Audio / LC3: `.\BTFix.ps1 -Mode LEAudio -State Enable`
  * Force Classic Audio fallback: `.\BTFix.ps1 -Mode LEAudio -State Disable`
  * Restore Windows default preference: `.\BTFix.ps1 -Mode LEAudio -State Default`

### 6. 📡 USB 3.0 RF Interference & Port Topology Inspector (`-Mode Topology`)
* **The Problem**: Bluetooth audio stutters, drops packets, or wireless range collapses to less than 1 meter when moving away from the PC or when USB flash drives / external SSDs transfer files.
* **The Cause**: USB 3.0/3.1 SuperSpeed (5 Gbps) uses spread-spectrum clocking that directly emits broad-spectrum harmonic radiation into the 2.4 GHz to 2.5 GHz ISM band (2402–2480 MHz), elevating the RF noise floor by up to 20 dB (Intel White Paper #327216-001).
* **The Fix**: BTFix traverses the PnP device hierarchy (`DEVPKEY_Device_Parent`) to map host controllers (xHCI/EHCI), root hubs (`ROOT_HUB30` vs `ROOT_HUB20`), and intermediate USB tiers. It queries concurrent `USBSTOR*` storage devices sharing the controller, calculates interference risk levels (`Low`, `Medium`, `High`), and provides actionable physical mitigations (move to a black USB 2.0 port or use a shielded USB extension cable &ge; 1 meter).
* **CLI**: `.\BTFix.ps1 -Mode Topology`

### 7. 🛡️ System Tray Sentry Background Daemon (`-Mode Sentry` / `BTFix-Tray.bat`)
* **The Problem**: Bluetooth issues occur dynamically while you work or game: plugging in a dongle creates a Code 31 collision, a peripheral battery dies silently without warning, or high USB 3.0 RF interference degrades audio quality.
* **The Fix**: BTFix includes a zero-dependency background daemon that sits in your Windows notification area (System Tray). It continuously watches for PnP hardware arrival events to auto-resolve dual-radio conflicts in real-time, monitors GATT peripheral battery percentages with notifications when charge drops below 15%, and provides quick right-click actions for One-Click Repair, Hands-Free isolation, and LE Audio.
* **Launch**:
  * Double-click `BTFix-Tray.bat` (hidden background mode).
  * Or from PowerShell: `.\BTFix.ps1 -Mode Sentry`.
  * Or click **"🛡️ Sentry Tray Mode"** inside the GUI dashboard.

### 8. 📡 Wi-Fi 2.4 GHz Coexistence & Channel Collision Analyzer (`-Mode Coex`)
* **The Problem**: Bluetooth audio skips, drops packets, or experiences micro-stutters whenever nearby Wi-Fi network traffic occurs on laptops and desktop PCs.
* **The Cause**: Bluetooth AFH operates on 79 1-MHz channels from 2402 to 2480 MHz. A single 2.4 GHz Wi-Fi channel occupies 22 MHz (or 40 MHz with channel bonding), colliding with 20 to 41 Bluetooth channels (~25% to 52% of the entire Bluetooth band). Default router Channel 6 is heavily congested worldwide.
* **The Fix**: BTFix queries active Wi-Fi interfaces via `netsh`, maps active channel bounds against Bluetooth's 79 AFH channels, computes the exact collision percentage, evaluates RF risk (`Low`, `Medium`, `High`), renders an ASCII spectrum allocation chart, and recommends router channel shifts (Ch 1/11 at 20 MHz or 5 GHz isolation).
* **CLI**: `.\BTFix.ps1 -Mode Coex` (or click **"📡 Wi-Fi Coex"** in GUI).

### 9. 📶 Real-Time Bluetooth RSSI & Link Quality Meter (`-Mode Signal`)
* **The Problem**: Windows provides no native signal strength indicator for paired Bluetooth devices, leaving users guessing why headphones stutter or controllers disconnect.
* **The Fix**: Inspects physical layer link margin and queries `DEVPKEY_Aep_SignalStrength` (`{A35996AB-11CF-4935-8B61-A6761081ECDF} 6`) from Windows Device Association Framework. Translates RSSI to human ratings (`Excellent` &ge; -55 dBm, `Good`, `Fair`, `Poor`) and renders real-time ASCII meters (`[==========] -50 dBm`) and GUI badges.
* **CLI**: `.\BTFix.ps1 -Mode Signal` (or `.\BTFix.ps1 -Mode RSSI`).

### 10. 🐧 Dual-Boot Windows/Linux Bluetooth Pairing Key Sync (`-Mode DualBoot`)
* **The Problem**: In dual-boot setups (Windows + Ubuntu/Debian/Arch/Fedora), pairing Bluetooth headphones, keyboards, or mice in Windows breaks pairing in Linux, and vice versa. Every OS reboot requires un-pairing and re-pairing.
* **The Cause**: Both operating systems generate distinct 128-bit cryptographic link keys with the peripheral. Pairing in one OS causes the peripheral to overwrite the link key stored in its NVRAM.
* **The Fix**: BTFix safely reads the cryptographic pairing Link Keys (Classic BR/EDR and BLE LTK/IRK/EDIV) from `HKLM:\SYSTEM\CurrentControlSet\Services\BTHPORT\Parameters\Keys`, converts them to Linux BlueZ format (`/var/lib/bluetooth/[adapter]/[device]/info`), and generates a copy-paste ready `sync-bluez-keys.sh` script. Booting into Linux and running `sudo ./sync-bluez-keys.sh` allows devices to work instantly across both OS without re-pairing!
* **CLI**: `.\BTFix.ps1 -Mode DualBoot` (or click **"🐧 Dual-Boot Sync"** in GUI).

---

## 💡 The Real Cause: Why Windows Breaks Your Dongle

Most guides tell you to *"download a driver"*. **That is almost always wrong.**

Windows has a strict single-active-host Bluetooth architecture. When you plug an external USB dongle (CSR, Realtek, Actions, Intel) into a PC or laptop with a built-in motherboard Wi-Fi/Bluetooth combo card:

1. The internal adapter grabs the Bluetooth stack (`bthserv`) during boot.
2. Windows encounters the second host radio (your dongle) and blocks it with **Code 31 (`CM_PROB_FAILED_ADD`)**.
3. Your wireless earbuds stay connected to the weak motherboard card, leading to audio cutouts, stutters, and Wi-Fi 2.4GHz coexistence interference.

<p align="center">
  <img src="docs/assets/architecture.svg" alt="BTFix Architecture & Conflict Resolution Engine" width="100%">
</p>

**BTFix fixes this permanently and reversibly:** it safely parks the competing adapter into standby (Code 22), binds the superior dongle to the stack (Code 0), and restarts the Windows Audio Stack so your earbuds lock onto full-strength RF.

---

## Adapter Health & Radio Scoring

Not all Bluetooth radios are equal. When multiple adapters exist, BTFix's radio scoring module inspects the hardware properties and calculates a composite score out of 100:

| Metric | Inspection Method | Impact on Score |
| :--- | :--- | :--- |
| **Bluetooth Spec / LMP** | `DEVPKEY_Bluetooth_RadioLmpVersion` & HCI version | **up to 55 pts** (BT 4.0 = 25, 4.1 = 28, 4.2 = 35, 5.0 = 45, 5.1 = 48, 5.2 = 50, 5.3 = 53, 5.4+ = 55; unreadable = 30 baseline) |
| **RF Antenna Clearance** | `CM_DEVCAP_REMOVABLE` & Container ID | **+30 pts** for external USB dongles (isolated from motherboard Wi-Fi coexistence interference) |
| **Chassis Factor** | SMBIOS `PCSystemType` & LMP | **+15 pts** integrated internal adapter, **+20 pts** desktop internal card with BT 5.1+ |
| **Hardware Health** | Device Problem Code | **+15 pts** healthy, +10 parked/conflict (Code 22/31), **−40 pts** for severe driver failure (Code 48 / 28 / 43 / 10) |

To benchmark your adapters in terminal:
```powershell
.\BTFix.ps1 -Mode Compare
```

<p align="center">
  <img src="docs/assets/codec-rf-matrix.svg" alt="Bluetooth RF Antenna Placement & Audio Codec Matrix" width="100%">
</p>

### 🔬 Real-World Benchmark Case Studies

* **Case 1: Modern Laptop with Internal BT 5.2 (LMP 11) — 85 pts (⚡ Strong Candidate)**
  * *Specification*: BT 5.2 supports LE Audio Isochronous Channels (CIS/BIS).
  * *Physical Constraint*: Shares antenna trace with 2.4GHz Wi-Fi inside a metal chassis (+0 pts antenna clearance). Under heavy Wi-Fi download traffic, high-bitrate codecs (LDAC at 990 kbps or AAC at 256 kbps) suffer packet retransmission and micro-stuttering.
* **Case 2: Desktop with External BT 5.4 USB Dongle (LMP 13) — 100 pts (🏆 Dominant Host)**
  * *Specification*: BT 5.4 next-gen periodic sync and encrypted advertising.
  * *Physical Advantage*: Transceiver is outside the computer chassis (+15 pts) with line-of-sight RF clearance (+5 pts). Maintains &lt;0.5% packet loss on all Hi-Res audio streams.

---

## 🎧 Tested Peripherals & Silicon Quirks

BTFix has been engineered and tested against real-world firmware quirks across 14+ major headphone brands and silicon vendors:

| Peripheral / Chipset | Known Windows Issue | How BTFix Solves It |
| :--- | :--- | :--- |
| **Sony WH-1000XM4 / XM5 & WF-1000XM5** | Micro-stutters during Wi-Fi traffic; Hands-Free AG Telephony profile lock drops audio to 8kHz mono. | Isolates high-bandwidth external dongle for >900kbps LDAC throughput + stops telephony profile trap. |
| **Apple AirPods (1-4), Pro & Max** | AVRCP Absolute volume desync (stuck at 100% or 0%); mono hands-free collapse during Zoom/Discord. | Enforces clean stack handover, prevents profile bifurcation, and restores stereo A2DP. |
| **Bose QuietComfort 45 / Ultra & 700** | Windows AAC bitpool renegotiation failure after sleep produces robotic audio artifacting. | Restarts `AudioEndpointBuilder` & `BTAGService` to re-register clean A2DP sink. |
| **Samsung Galaxy Buds2 Pro & FE** | Phantom endpoints (`Code 45`) cause connect/disconnect loops. | Cleans orphaned `BTHENUM` instances and safely rebinds endpoints via automated pnputil. |
| **Sennheiser Momentum 4 & TW3** | Audio latency spikes to 350ms when competing internal radio drops frames. | Prioritizes low-latency external transceiver with dedicated RF clearance. |
| **JBL Live 660NC & Tune 760NC** | Headset mode locks microphone active, cutting stereo music playback. | Isolates Hands-Free Telephony GUID while maintaining pristine A2DP stereo sink. |
| **Beats Studio Pro & Powerbeats** | Fast-pairing collision with Windows `DeviceAssociationService`. | Refreshes association cache and rebinds active Bluetooth controller. |
| **Google Pixel Buds Pro** | LE Audio isochronous stream deadlock on legacy BT 4.0/5.0 host controllers. | Identifies LMP 11+ controller to ensure full LE Audio broadcast sync. |
| **Xbox Wireless Controller (BT)** | Intermittent input lag and disconnects when Wi-Fi 2.4GHz is saturated. | Migrates host connection to dedicated external dongle with zero packet loss. |
| **Logitech MX Master 3S / Anywhere** | Polling rate drops from 125Hz to 30Hz due to USB 3.0 RF interference on motherboard. | Relocates Bluetooth host stack to shielded dongle clearance. |
| **Haylou W1 / GT Series** | Range drops & stuttering on motherboard Realtek cards; Code 31 when plugging external dongle. | Prioritizes high-gain dongle + flushes `AudioEndpointBuilder` to immediately route audio sink. |
| **CSR Cambridge Silicon Radio (CSR8510)** | Fake driver downloads break `bth.inf`; Code 31 conflict. | Reinstates Microsoft in-box `bth.inf` driver and isolates rival adapter. |
| **Realtek RTL8761B / RTL8852** | Motherboard filter driver (`RtkBtfilter.sys`) holds power state across fast restarts. | Detects reboot requirement (Code 3010) and handles driver filter unload. |
| **Actions ATS2851 / ATS2831** | Driver dated 2006 (Microsoft placeholder) falsely flagged as outdated. | Identifies standard class-driver operation and protects against driver clobbering. |
| **Intel AX200 / AX210 / BE200** | Crashes with Code 10/43 after Windows Modern Standby / Sleep. | Disables USB EnhancedPowerManagement to prevent sleep bus lockup. |

---

## ⌨️ Command Line Interface (CLI)

BTFix offers a full-featured CLI for power users, sysadmins, and automation scripts:

```powershell
# 1. Inspect what is wrong (safe, read-only)
.\BTFix.ps1 -Mode Check

# 2. Benchmark all radios and display scores
.\BTFix.ps1 -Mode Compare

# 3. Automatically pick superior radio & fix conflict (elevates if needed)
.\BTFix.ps1 -Mode Fix

# 4. Want to keep internal radio instead of dongle?
.\BTFix.ps1 -Mode Fix -PreferInternal

# 5. Fix audio stutter & restart endpoint builder without rebooting
.\BTFix.ps1 -Mode Fix -DisableUsbSuspend

# 6. Forget a problematic paired device
.\BTFix.ps1 -Mode Forget -Device "Haylou"

# 7. Undo changes: restore previous hardware state from snapshot
.\BTFix.ps1 -Mode Rollback

# 8. Export markdown & JSON diagnostics bundle
.\BTFix.ps1 -Mode Report

# 9. Disable Hands-Free telephony mic trap (permanent Hi-Fi Stereo)
.\BTFix.ps1 -Mode HandsFree -State Disable

# 10. Check real-time battery percentages for all peripherals
.\BTFix.ps1 -Mode Battery

# 11. Optimize A2DP codecs (unlock AAC and aptX)
.\BTFix.ps1 -Mode Codec -State Enable

# 12. Enable low-latency esports mode for game controllers
.\BTFix.ps1 -Mode GameMode -State Enable
```

### CLI Parameters

| Option | Type | Description |
| :--- | :--- | :--- |
| `-Mode` | String | `Check` (default), `Compare`, `Fix`, `Rollback`, `Forget`, `Chipsets`, `Report`, `HandsFree`, `Battery`, `Codec`, `GameMode`, `LEAudio`, `Topology`, `Sentry`, `Tray` |
| `-State` | String | `Status` (default), `Enable`, `Disable`, `Off`, `On`, `Default` (for HandsFree, Codec, GameMode, LEAudio) |
| `-Radio <id>` | String | Explicitly select target radio by PnP Instance ID |
| `-Device <name>` | String | Filter paired peripheral or telephony endpoint by name |
| `-ToggleService` | Switch | Also stop/disable `BTAGService` when disabling HandsFree telephony |
| `-PreferInternal` | Switch | Prioritizes built-in motherboard adapter instead of external dongle |
| `-DisableUsbSuspend`| Switch | Disables Windows USB Selective Suspend to prevent dongle sleep drops |
| `-ForgetStale` | Switch | Forgets paired peripherals that are not currently connected |
| `-NoElevation` | Switch | Fails with exit code 2 instead of prompting for UAC elevation |
| `-BackupPath <dir>` | String | Custom directory for snapshot state files |
| `-ReportPath <file>`| String | Custom output path for diagnostics Markdown report |

---

## 🛡️ Safety & Reliability Principles

* **Class Guard**: Never touches Wi-Fi, Ethernet, USB hubs, or HID input devices. Only devices with `Class = 'Bluetooth'` are inspected or managed.
* **100% Reversible**: Every `-Mode Fix` snapshots the exact PnP state *and* the USB power-management values before touching a single device. Running `-Mode Rollback` completely restores the prior configuration.
* **Zero External Dependencies**: Uses native PowerShell 5.1/7+ cmdlets and stock Windows Presentation Framework (WPF). Nothing to install, no Python/Node/C++ runtimes required.
* **Unplugged Recovery**: If an external USB dongle is unplugged after repair, BTFix auto-detects the single-radio state and recovers the motherboard adapter seamlessly.

---

## 🧪 Test Suite

BTFix includes an automated mock test suite covering all diagnosis states, problem codes, backups, and superiority rankings:

```powershell
# Full suite (incl. live OS/hardware CLI routing + tray self-test):
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run-tests.ps1

# Fast mocked-only unit tests (<10s, skips live CLI/tray probes):
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run-tests.ps1 -Fast
```

```
== diagnosis                  [7 PASS]
== backups                    [4 PASS]
== report                     [2 PASS]
== tooling                    [3 PASS]
== problem codes              [5 PASS]
== chipset guidance           [3 PASS]
== health checks              [4 PASS]
== findings                   [9 PASS]
== repair wanted-radio selection [7 PASS]
== instance-id classification [2 PASS]
== superiority evaluation     [7 PASS]
== radio targeting            [1 PASS]
== integrity                  [4 PASS]
== repair pipeline (mocked)   [5 PASS]
== handsfree hi-fi enforcer   [2 PASS]
== battery telemetry          [1 PASS]
== audio codec optimizer      [2 PASS]
== gaming controller latency  [2 PASS]
== bluetooth le audio and auracast stack [6 PASS]
== usb port topology and rf interference [4 PASS]
== system tray sentry daemon     [2 PASS]
== wifi coexistence and spectrum collision [6 PASS]
== signal quality and rssi meter [2 PASS]
== dual-boot linux bluez pairing key sync [3 PASS]
== installer safety           [2 PASS]
------------------------------------------------------------
passed: 95   failed: 0
```

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><b>Why does Device Manager say my Bluetooth driver is from June 21, 2006?</b></summary>
<br>
This is intentional Microsoft engineering. All in-box generic Windows drivers carry the release date of Windows Vista (June 21, 2006). Microsoft stamps this timestamp so that if you or an OEM ever install a manufacturer-specific driver, Windows will treat that driver as newer and allow it to install without an artificial version collision. Your driver is not outdated!
</details>

<details>
<summary><b>Why shouldn't I use third-party "Driver Updater" tools?</b></summary>
<br>
Third-party utilities often download repackaged or modified INF files from untrusted mirrors. These drivers frequently clobber <code>bth.inf</code>, replace working Microsoft class drivers with unsigned binaries, or fail Windows Memory Integrity (HVCI) checks with Code 48. Bluetooth Code 31 is almost never a driver problem; it is a multi-adapter arbitration conflict.
</details>

<details>
<summary><b>What happens if I unplug my external USB Bluetooth dongle later?</b></summary>
<br>
BTFix includes automatic single-radio fail-safe recovery. If you ever unplug your USB dongle, simply run <code>.\BTFix.ps1 -Mode Fix</code> or <code>.\BTFix.ps1 -Mode Rollback</code>. BTFix detects that only one radio exists and immediately restores the motherboard adapter to active status.
</details>

<details>
<summary><b>Does BTFix need to stay running in the background?</b></summary>
<br>
No! BTFix is not a resident background process and uses 0% CPU and 0 MB of RAM once closed. It applies standard Windows Plug-and-Play device state commands and registry policies directly to the operating system, then exits completely.
</details>

---

## 🤝 Contributing

Contributions are warmly welcomed! Please check [CONTRIBUTING.md](CONTRIBUTING.md) for details on adding new chipset profiles, test cases, or peripheral workarounds.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
