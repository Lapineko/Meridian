<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Meridian Logo" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian</h1>

<p align="center">
  <strong>Beyond boundaries, a direction of your own.</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="License: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="Platform: Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 or later"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="Privacy: local-first, zero telemetry"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <a href="zh-TW.md">正體中文</a> · <strong>English</strong> · <a href="fr.md">Français</a> · <a href="de.md">Deutsch</a> · <a href="ja.md">日本語</a> · <a href="es.md">Español</a> · <a href="ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Meridian main window" width="850">
</p>

## Overview

**Meridian** is an iOS location simulation and debugging tool for mobile app developers and testers, running on the Windows desktop. Built on Apple's official DVT (Developer Tools) debugging protocol, it delivers a specified WGS 84 coordinate as a simulated location to an iPhone or iPad over USB, helping you debug LBS behavior, map rendering, and timezone logic across geographic regions.

The frontend is drawn natively with **C++20 + Win32 + GDI+**, with no Electron, Qt, or WebView2 runtime dependencies; device communication is handled by a Python engine frozen into a separate process, pinned to `pymobiledevice3 11.12.5`. The UI renders its own vector world map (Natural Earth data) and ships with 9 Apple landmark presets. The interface is available in Simplified Chinese, Traditional Chinese, and English, and follows the system language automatically.

> Meridian is an independent open-source tool and is not affiliated with Apple Inc. in any way.

## Key Features

- **Native and lightweight**: C++20 / Win32 / GDI+ custom-drawn UI, statically linked against the GCC runtime, no third-party UI runtime required.
- **Custom vector map**: bundled Natural Earth 1:110m land data; click the map to pick a point. Coordinates use WGS 84.
- **Landmark presets**: 9 built-in Apple landmark presets around the world (see the "Preset Landmarks" section below), or enter any latitude/longitude manually.
- **Standard debugging interface**: uses the RSD / DVT channel of pymobiledevice3 to call the system's Location Simulation debugging interface — a standard developer debugging capability.
- **Developer Mode guidance**: detects the device's Developer Mode status and can send an enable request to the device (final confirmation happens on the device).
- **Session-level restoration**: ending a session or closing the window actively clears the simulated location; if restoration is not confirmed by the device, the UI keeps showing a warning instead of falsely reporting success.
- **Privacy first**: zero telemetry, no log uploads; device identifiers never cross the process boundary — the UI talks to the engine only through random temporary tokens.
- **Multilingual UI**: Simplified Chinese / Traditional Chinese / English, automatically selected from the Windows display language, with manual switching.

## Interface Preview

| Workspace | Guide | About & Privacy |
| :---: | :---: | :---: |
| ![Workspace](../screenshot.png) | ![Guide](../guide.png) | ![About & Privacy](../privacy.png) |

## Quick Start

### Prerequisites

- **Operating system**: Windows 10 or Windows 11 (x64).
- **Drivers**: install the official [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k) app or the latest iTunes to obtain the Apple Mobile Device USB driver.
- **Cable**: a USB data cable that supports data transfer (original or MFi-certified).

### Steps

1. Download `Meridian-0.1.0-windows-x64.zip` from the [Releases](https://github.com/Lapineko/Meridian/releases) page of this repository.
2. **Extract the archive completely** to any folder, keeping `Meridian.exe` in place relative to the `engine/`, `data/`, and `assets/` folders.
3. Double-click `Meridian.exe` to launch it (the UI language follows the system; you can also switch with the language button to the left of the top tab bar).
4. Connect your iPhone to the PC with a USB data cable, unlock the phone, and tap **"Trust This Computer"** in the prompt.
5. Make sure Developer Mode is enabled on the device (see the "Developer Mode" section below), then click **"Scan Devices"**.
6. Select the device from the dropdown, then click a landmark preset, click **"You Are Here"** to fill in an approximate coordinate from your current network, or type WGS 84 coordinates directly, and finally click **"Start Simulation"**.
7. Open the built-in Maps app on the iPhone to observe the location change.
8. When finished, click **"Restore Real Location"** and confirm in Maps on the phone that the real location is back.

## Developer Mode

Location simulation requires the device to be in Developer Mode. On Windows you can enable it in either of the following ways:

**Method 1: enable it manually on the phone (recommended)**

Go to iPhone **Settings → Privacy & Security → Developer Mode**, turn it on, and restart when prompted.

**Method 2: let Meridian send an enable request**

The software can send a Developer Mode enable request to the selected device via the AMFI service; the device then reboots, and final confirmation still takes place on the phone screen.

> [!IMPORTANT]
> Due to iOS security mechanisms, the request is rejected by the system while a lock screen passcode is set (the software shows a corresponding error). If you choose this method, first turn off your lock screen passcode yourself in **Settings → Face ID & Passcode** on the phone (Face ID is temporarily disabled as well). **Meridian never reads, records, or stores your passcode.** After the request is sent, the iPhone reboots automatically; confirm "Turn On Developer Mode" on the phone screen, and **immediately re-enable your passcode and Face ID afterwards**. Devices already in Developer Mode do not need the passcode turned off.

## Scope, Limits & Compatibility

- **How it works**: the tool calls the system's location simulation interface through the standard DVT protocol, changing the simulated GPS coordinate the device reports. A successful interface call only means the protocol flow completed — **it is not an independently verified GPS fix of the device's actual location**.
- **OS versions**: the source code enforces **iOS 17.4 or later** (older versions are explicitly rejected). Availability on newer versions depends on support in `pymobiledevice3 11.12.5` and the matching personalized Developer Disk Image (DDI); the first connection may need to download an image matching the current iOS version over the network.
- **Verification status**: unit tests run against simulated devices and cover coordinate validation, anonymous device discovery, session restoration, unplug detection, and similar logic; **actual GPS behavior and compatibility with the latest iOS versions have not been verified on real hardware** — see [docs/verification.md](../verification.md). This document provides no compatibility or success guarantee.
- **Regional service restrictions**: simulating GPS coordinates **does not and cannot promise to unlock any region-gated system service** (such as Apple Intelligence). The availability of such features depends on the device chip, iOS version, system language, Siri settings, and Apple's server-side policies. According to [Apple's official documentation](https://support.apple.com/en-us/121115), on iPhone models purchased in mainland China, features such as Apple Intelligence are not available; this tool **does not modify your Apple Account region, does not tamper with the hardware sales region, and cannot bypass system-level or server-side authorization**.
- **Location restoration**: closing the window normally or clicking "Restore Real Location" actively clears the simulated state. If an unexpected disconnect, crash, or forced termination occurs, restoration may not have taken effect — the UI keeps warning you in that case; reconnect and click restore, or simply reboot the iPhone (a reboot resets the simulated location).
- **Apple Watch**: paired accessories such as Apple Watch may theoretically be affected synchronously, but the author does not own such a device for hands-on verification and has not written Watch-specific routines; community contributions for such adaptations are welcome.

## Preset Landmarks

Presets are defined in [`data/presets.json`](../../data/presets.json); coordinates come from Apple's public pages (structured data from retail store pages; Apple Park is an approximate campus center). Presets are only shortcuts for picking representative locations — all coordinates behave equivalently at the protocol level. For precise spots, enter WGS 84 values directly.

| Region | Landmark | Latitude | Longitude |
| :--- | :--- | ---: | ---: |
| United States | Apple Park campus | 37.334643 | -122.008972 |
| United States | Apple Park Visitor Center | 37.332890 | -122.005200 |
| Hong Kong, China | Apple ifc mall | 22.284630 | 114.159172 |
| Japan | Apple Marunouchi | 35.680176 | 139.763855 |
| United Kingdom | Apple Regent Street | 51.514240 | -0.142140 |
| Germany | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| France | Apple Champs-Élysées | 48.872217 | 2.301233 |
| Singapore | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| Australia | Apple Sydney | -33.868890 | 151.206780 |

## Privacy & Network Transparency

- **Zero telemetry, local first**: no device names, serial numbers, UDIDs, location traces, or crash logs are recorded; there is no background resident process, account system, or any data reporting mechanism.
- **Process isolation**: device identifiers are used only inside the background engine process; the UI frontend interacts solely through random temporary tokens, with nothing written to disk or logs; raw output and exception text from third-party libraries are discarded.
- **Transparent network behavior**:
  - All location changes happen inside the USB channel between your PC and your own device.
  - Mounting a personalized Developer Disk Image (DDI) for the first time may require connecting to Apple's official servers to download a matching signed image.
  - Clicking **"You Are Here"** makes a read-only HTTPS query to public IP geolocation services (ipapi.co / ipwho.is) to fill in an approximate reference coordinate; the query transmits no hardware identifiers and keeps no location logs.

## Architecture

- **Frontend**: `src/main.cpp` — a C++20 / Win32 / GDI+ single-window application with a custom-drawn map and controls, DPI-aware.
- **Engine**: `backend/bridge.py` — frozen with PyInstaller into `engine/meridian-engine.exe`; communicates with the frontend over anonymous pipes as JSON Lines (commands on stdin / events on stdout), without a shell and without opening any network listener.
- **Device channel**: USB discovery → pairing and Developer Mode check → personalized DDI mount → UserspaceRsdTunnel → DVT LocationSimulation; USB presence is checked every 2 seconds during a session, and every step has a timeout bound except for a few, such as the DDI download.
- For the detailed design, see [docs/architecture.md](../architecture.md).

## Building from Source

### 1. Cross-compile the C++ frontend in WSL

Recommended: Ubuntu 24.04 (WSL 2) with MinGW-w64 cross-compilation:

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

The output is written to `.build/windows/Meridian.exe`, statically linked against the GCC runtime.

### 2. Freeze the Python engine and package on Windows

Run the following in Windows PowerShell (Python 3.12 x64), in order:

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` performs, in order: the full unit test suite → freezing the engine into `release/Meridian/engine` → engine and frontend self-tests (`--self-test`) → privacy and sensitive-information audits → producing `Meridian-0.1.0-windows-x64.zip`, the source archive, and a SHA256 checksum manifest, followed by a portable-package smoke test. The CI workflow lives in [.github/workflows/build.yml](../../.github/workflows/build.yml).

### 3. Command-line and self-test tools

- `ios_location_tool.py`: an optional CLI frontend, e.g. `python ios_location_tool.py --preset 1`, `python ios_location_tool.py --lat 37.334643 --lon -122.008972`, or `--clear` (requires the dependencies from `requirements.txt` to be installed first).
- `diagnose_system.py`: prints a JSON dependency self-check (OS, Python and pymobiledevice3 versions, coordinate validation result).
- `Meridian.exe --self-test report.json`: runs the native UI self-test; `Meridian.exe --render-preview out.png [page 0-2] [language 0-2]`: renders a UI preview off-screen.
- `engine/meridian-engine.exe --self-test`: import-only self-test of the frozen engine (does not connect to a device).

## Contributing

Improvements to compatibility, accessibility, map interaction, and wording are welcome; see [CONTRIBUTING.md](../../CONTRIBUTING.md) for conventions. Key points:

- The backend's stdout may only carry anonymous JSON events; do not add raw exceptions, UDIDs, device names, or full command logs.
- Never write "command sent" as "physical location verified"; restoration failures must be visible in the UI.
- After changing device logic, run `python -m unittest discover -s tests -v`.
- Issue reports should contain only the iOS version, device class, app version, anonymous error code, and reproduction steps; do not submit pairing records, Apple IDs, serial numbers, or personal location information (see [SECURITY.md](../../SECURITY.md)).

## Disclaimer & Acceptable Use

> [!IMPORTANT]
> This project is an open-source mobile development testing and technical research tool.

1. **Intended use**: solely for mobile app developers debugging LBS scenarios, testing map behavior across regions, and academic research into low-level communication protocols.
2. **Prohibited abuse**: the software must not be used for any activity that violates laws and regulations, infringes the legitimate rights of third parties, or undermines fair competition, including but not limited to:
   - fraudulent order placement, order grabbing, or dispatch fraud on ride-hailing, freight, or instant-delivery platforms;
   - fake location and clock-in fraud in enterprise attendance software;
   - cheats, botting, or profit-farming that undermine fair play in online games;
   - evading regulatory policies or violating third-party Terms of Service (ToS).
3. **Limitation of liability**: the authors and contributors accept no liability for legal disputes, administrative penalties, account bans, data loss, or hardware failures suffered by any individual or organization directly or indirectly from using or distributing this software. Downloading, cloning, building, or running this software constitutes acceptance of these rules.

## License & Credits

- This project is open-sourced under the **[GPL-3.0-or-later](../../LICENSE)** license.
- The device communication protocol is based on [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5 (GPL-3.0-or-later).
- JSON parsing uses [nlohmann/json](https://github.com/nlohmann/json) 3.12.0 (MIT, vendored in `third_party/`).
- Map data uses [Natural Earth](https://www.naturalearthdata.com/) 1:110m land data (public domain).
- For all other third-party dependencies and full license texts, see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) and the `licenses/` directory inside the release package.
- Meridian is an independent open-source tool and is not affiliated with or endorsed by Apple Inc.
