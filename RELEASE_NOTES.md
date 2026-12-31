# Vivimagic GC Suite — v2.1.0

**Next-Gen 4-Port GameCube Controller Adapter Driver, Live System Tray, Dual XInput/DS4 Emulation & Firmware SDK**

Supports **Official Nintendo WUP-028**, **Mayflash W012**, **MEIRIYFA**, **Nyko**, **Kelux / Piranha / Intec / Hitbox**, **Input Integrity Lossless / GC Pocket+**, plus **Universal Legacy PC-Mode / 2-Port / Raphnet / 8BitDo Gbros** fallback.

---

## Highlights & What's New in v2.1.0

### In-App Live Bridge Controls (Full System Tray Parity)
- **Dedicated `Bridge Controls` Button in the App Header**: Access every live bridge setting right inside **Vivimagic GC Suite** — no need to use or even enable the Windows System Tray pop-up menu.
- **2-Tab Settings & Bridge Controls Dialog**: Seamlessly switch between **Live Bridge Controls** and **General, Tray & Updates** inside the Settings modal.
- **Full Instant Hot-Reload Control Panel**:
  - **Nintendo Button Layout (`A↔B, X↔Y`)**: Toggle `OFF` / `ON` live.
  - **Virtual Controller Mode**: Switch between **Xbox 360 (XInput)** and **Sony DualShock 4 (`054C:05C4`)** on the fly.
  - **Trigger Curve**: Choose **Pure Analog (0–100%)**, **Hair-Trigger (Digital)**, or **Analog + Hard Click** live.
  - **Dolphin Handover Mode**: Switch between **Foreground Focus Only** and **Any Open Dolphin Window** live.
  - **Bridge Runtime Actions**: **Pause Bridge for Dolphin / Resume Bridge**, **Re-Center All Sticks (P1–P4)**, and **Exit / Start Vivimagic Bridge** right from the app.
- **Two-Way Real-Time Sync**: Changes made inside the app update the running bridge and System Tray labels instantaneously (and vice versa), and persist cleanly across restarts even when the System Tray icon is disabled.
- **Tray Menu Label Polish**: Fixed the missing `&` in `Open Setup & Live Tester...` in the Windows System Tray pop-up menu.

### Core v2 Suite Capabilities Included
- **True Smooth 0–100% Analog Triggers** with 1000 Hz MMCSS low-jitter polling, per-port P1–P4 octagonal gate calibration, anti-snapback filter, and Sigma-Delta PWM rumble.
- **GameCube-Authentic 5×2 Live Controller Tester** with automatic live adapter status synchronization and crisp Light/Dark Mode `ThemedFlatButton` styling.
- **Built-In GitHub Auto-Update Checker** targeting `Vivimagic/GameCube-Bridge-Studio` releases.
- **Cross-Platform Native Installers**: Windows WinForms `.exe`, macOS Universal `.dmg` / `.app.zip`, and Linux/Steam Deck `.deb` / `.tar.gz` / `.sh`.

---

## Downloads

| Platform | File | Notes |
| --- | --- | --- |
| **Windows 10 / 11 (64-bit)** | `Vivimagic-GC-Suite-v2.1.0-win-x64.exe` | Run directly — silent WinUSB binding + ViGEmBus + Live Tester |
| **macOS (Apple Silicon & Intel)** | `Vivimagic-GC-Suite-v2.1.0-macos-universal.dmg` | Open DMG and drag **Vivimagic GC Suite.app** to Applications |
| **macOS (Portable Archive)** | `Vivimagic-GC-Suite-v2.1.0-macos-app.zip` | Resource-fork-safe zip of `Vivimagic GC Suite.app` |
| **Linux (Debian / Ubuntu)** | `vivimagic-gc-suite_2.1.0_all.deb` | Native package with udev rules + `/dev/uinput` daemon |
| **Linux / Steam Deck (Portable)** | `Vivimagic-GC-Suite-v2.1.0-linux.tar.gz` | Includes GUI installer, SVG icon, and quick-start guide |
| **Linux (Direct Script)** | `Vivimagic-GC-Suite-v2.1.0-linux.sh` | Run `chmod +x` and execute directly |
| **Verification** | `SHA256SUMS.txt` | SHA-256 checksums for every release binary |

## Quick Start
1. Flip your GameCube adapter switch to **Wii U / Switch (NS)** mode and plug in **both** the Black (Data) and Gray (5V Rumble) USB cables.
2. Run the installer for your operating system above and click **Install Driver** (or **Reinstall Fresh Settings** if upgrading from v1).
3. Click **Test Pad** to verify smooth 0–100% analog triggers, sticks, all 10 GameCube buttons, and rumble motors live.

---
Copyright (c) 2026 Ashley Glover. All Rights Reserved.
