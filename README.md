<p align="center">
  <img src="assets/01_github_hero_banner.png" width="100%" alt="Lights — True hardware brightness and contrast control with real Liquid Glass refraction for Windows 11">
</p>

<p align="center">
  <a href="https://github.com/mohoomohoo/lights/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/Download%20Lights-for%20Windows-0078D6?style=for-the-badge" height="42" alt="Download Lights for Windows"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v0.4.0%20beta-6C8CFF" alt="Version v0.4.0 beta">
  <img src="https://img.shields.io/badge/Windows%2011-x64-0078D6" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/idle%20RAM-~10%20MiB-5BD68A" alt="~10 MiB idle">
  <img src="https://img.shields.io/badge/closed%20GPU-0%25-5BD68A" alt="0% GPU">
  <img src="https://img.shields.io/badge/Free-%C2%B7%20Offline-8E95A5" alt="Free · Offline">
  <a href="https://github.com/mohoomohoo/lights/stargazers"><img src="https://img.shields.io/github/stars/mohoomohoo/lights?style=flat&color=FFD60A&logo=github" alt="GitHub stars"></a>
  <a href="https://github.com/mohoomohoo/lights/releases"><img src="https://img.shields.io/github/downloads/mohoomohoo/lights/total?color=5BD68A&label=downloads" alt="Total downloads"></a>
</p>

<p align="center">
  <a href="#features"><b>Features</b></a> &nbsp;·&nbsp;
  <a href="#quick-start"><b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#compatibility"><b>Compatibility</b></a> &nbsp;·&nbsp;
  <a href="#security"><b>Security &amp; Privacy</b></a> &nbsp;·&nbsp;
  <a href="#faq"><b>FAQ</b></a> &nbsp;|&nbsp;
  <b>English</b> &nbsp;/&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<h3 align="center">True hardware brightness &amp; contrast control for Windows 11 multi-monitor desks.<br>Cursor-following hotkeys. Real Liquid Glass refraction. Free, offline, zero telemetry.</h3>

<p align="center">
  <sub>Freeware (closed-source) · No-install Portable ZIP (67.1 MiB) · SHA-256 verified · Windows 11 24H2 / 25H2 (x64)</sub>
</p>

---

<a id="features"></a>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Point at a screen. Adjust its real backlight.</h3>
      Native <b>DDC/CI</b> for external monitors and <b>WMI</b> for laptop panels — never a washed-out gray software overlay. Press <code>Alt + F11</code> / <code>Alt + F12</code> and only the monitor under your cursor responds.
    </td>
    <td width="50%" valign="top">
      <h3>Real Liquid Glass on Windows 11</h3>
      Built on a custom <b>D3D11 + HLSL + DirectComposition</b> optical refraction engine. Crisp curved-edge highlights and live refraction while dragging — even when Windows transparency effects are turned off.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Fast tray flyout &amp; display groups</h3>
      Left- or right-click the tray icon to open the compact glass flyout. Drag it anywhere by empty space, or group displays for <b>offset sync</b> or <b>proportional sync</b>.
    </td>
    <td valign="top">
      <h3>Quiet in the background</h3>
      Around <b>~10 MiB</b> RAM at cold idle and <b>0% GPU</b> when windows are closed. Completely offline with zero accounts, zero analytics, and zero ads.
    </td>
  </tr>
</table>

---

### Cursor-Following Hardware Dimming &amp; Optical HUD

<p align="center">
  <img src="assets/02_feature_hud_refraction.png" width="100%" alt="Lights optical refraction HUD showing cursor-following hardware brightness adjustment">
</p>

- **Zero mis-adjustments**: Move your pointer onto any monitor and press **`Alt + F11`** (dim) or **`Alt + F12`** (brighten) to control only that display's real hardware backlight.
- **Smooth hold &amp; cross-monitor follow**: Hold the hotkey for continuous adjustment; slide your cursor onto an adjacent display while holding and Lights switches targets automatically, stopping the instant you release.
- **Clean HUD choices**: Pick between a minimal **numeric readout** or a **20-segment bar**, paired with custom hotkeys, custom step sizes, and three target-display strategies.

---

### Compact Tray Flyout &amp; Custom Display Groups

<p align="center">
  <img src="assets/03_feature_tray_and_groups.png" width="100%" alt="Lights tray flyout with live drag refraction and custom display groups">
</p>

- **Unified tray interaction**: Left-click or right-click the tray icon to toggle the compact Liquid Glass flyout. Grab any empty area to reposition it with live optical refraction.
- **Multi-monitor groups**: Combine displays into custom groups using **Offset Sync** (keeps each monitor's relative brightness delta) or **Proportional Sync** (scales screens together).
- **Thoughtful typography &amp; craft**: Ships with licensed **OPPO Sans 4.0** and the original **Prism Halo** icon.

---

### Four-Tab Settings with Dark, Light &amp; Auto Glass

<p align="center">
  <img src="assets/04_feature_settings_dark_light.png" width="100%" alt="Lights single-column settings window in dark and light glass themes">
</p>

A clean single-column layout organized into four focused tabs, with **Dark**, **Light**, and **Auto** glass appearances:

| Tab | What it controls |
| --- | --- |
| **Displays** | Per-display brightness, safety floor (`0 / 10 / 15 / 25%`), lock or disable individual screens, explicit hardware contrast (`VCP 0x12`) probe with one-click undo |
| **Groups** | Create custom multi-monitor groups with Offset Sync or Proportional Sync |
| **Hotkeys &amp; HUD** | Custom shortcuts, step size, 3 target-display modes, numeric / 20-segment bar HUD, launch at startup |
| **Diagnostics** | Inspect hardware channel status and export a one-click diagnostic JSON for compatibility reports |

---

<a id="quick-start"></a>

## Quick Start

1. Download **`Lights-0.4.0-win-x64-portable.zip`** (67.1 MiB) from [GitHub Releases](https://github.com/mohoomohoo/lights/releases/tag/v0.4.0) and optionally verify it with `SHA256SUMS.txt`.
2. Extract the portable archive to any permanent folder and run **`Lights.exe`** — no installer required.
3. Hover over any monitor and press **`Alt + F11`** / **`Alt + F12`**, or click the system tray icon to open the quick flyout.

> **External monitors**: Make sure **DDC/CI** is enabled in your monitor's built-in OSD menu before use.

---

<a id="compatibility"></a>

## Compatibility &amp; Honest Limits

Lights `v0.4.0` is a public beta. Here is what has been verified on real hardware and where known limits apply:

| Scope | Status | Details |
| --- | --- | --- |
| **OS &amp; Architecture** | Verified | Windows 11 `24H2` / `25H2` (`win-x64`). macOS and ARM64 are not supported. |
| **Standard `0–100` DDC/CI Monitors** | Verified | Tested on external displays including MSI and ASUS ROG monitors. Requires `DDC/CI` enabled in the monitor OSD. |
| **Laptop Internal Panels (WMI)** | Public Beta | Native WMI brightness channel is built in and actively being verified across laptop models. |
| **Hardware Contrast (`VCP 0x12`)** | Explicit Probe | Probed on demand inside the **Displays** tab with one-click undo. Some HDR / OLED picture modes lock hardware contrast in firmware. |
| **Non-`0–100` Native Range Displays** | Experimental | Monitors using non-standard native VCP ranges may show uneven steps or range offsets. |
| **Docks / Adapters / KVM / DisplayLink** | Hardware Limit | Some hubs, dongles, KVMs, and DisplayLink bridges block DDC/CI commands between Windows and the monitor. |

---

<a id="security"></a>

## Security, Privacy &amp; Verification

- **100% offline, zero telemetry**: Lights makes no network connections and collects no usage data. All settings are stored locally under `%LocalAppData%\Lights\`.
- **Transparent hotkey hook**: Global hotkeys use `WH_KEYBOARD_LL` strictly to detect your bound shortcut combinations locally. Keystrokes are never recorded, stored, or transmitted.
- **Windows SmartScreen notice**: As a free public beta without a commercial code-signing certificate yet, Windows SmartScreen may show an unrecognized-app warning on first launch. After verifying the download source and SHA-256 hash, click **More info → Run anyway**.
- **SHA-256 verification** (`v0.4.0`):

```text
Lights-0.4.0-win-x64-portable.zip  ca9880510c7abc0738bfd6f9b0d7a2fae7c3b902a810708f122fde371c7d2d4b
Lights.exe                         74bffa6ceb6e07a19215527127b8ad86d50215a8a0e1948982f2704f49f46b76
```

```powershell
Get-FileHash .\Lights-0.4.0-win-x64-portable.zip -Algorithm SHA256
```

---

<a id="faq"></a>

## FAQ

<details>
<summary><b>My external monitor does not respond to brightness changes. What should I check?</b></summary>
<br>
1. Open your monitor's physical OSD menu and verify that <b>DDC/CI</b> is turned on.<br>
2. If you connect through a USB-C dock, adapter, KVM switch, or DisplayLink hub, test a direct DisplayPort / HDMI connection — many intermediaries filter out DDC/CI packets.<br>
3. Check whether an HDR or OLED preset is locking backlight or contrast controls.<br>
If it still fails, export a diagnostic JSON from the <b>Diagnostics</b> tab and attach it to a GitHub Issue.
</details>

<details>
<summary><b>Is Lights open source?</b></summary>
<br>
No. Lights is <b>free, closed-source freeware</b> distributed at no cost via GitHub Releases. This repository hosts documentation, standalone portable releases, SHA-256 checksums, and public compatibility issue tracking.
</details>

<details>
<summary><b>Why is hardware contrast hidden behind a manual probe?</b></summary>
<br>
Monitor firmware implementations of <code>VCP 0x12</code> vary widely, and some HDR / OLED profiles lock or misreport contrast values. Probing explicitly inside <b>Displays</b> — paired with one-click undo — prevents unintended changes to your calibrated look.
</details>

<details>
<summary><b>How do I completely remove Lights?</b></summary>
<br>
Lights is a standalone portable build with no installer. If you enabled launch at startup, toggle it off in <b>Hotkeys &amp; HUD</b>, exit Lights from the tray, delete the extracted folder, and optionally remove <code>%LocalAppData%\Lights\</code>.
</details>

---

## Report a Compatibility Issue

Multi-monitor hardware varies across vendors, cables, and firmware. If you run into a display that won't respond or want to share laptop WMI beta results, open an [Issue](https://github.com/mohoomohoo/lights/issues) with:

```text
- Windows build: e.g. Windows 11 24H2 / 25H2 (x64)
- Display / laptop model:
- Connection: Direct DP / HDMI / USB-C, or dock / adapter / KVM model
- Monitor OSD state: DDC/CI enabled? HDR / OLED mode active?
- What happened:
- Diagnostic JSON: attach the file exported from the Diagnostics tab
```

<p align="center">
  <br>
  <a href="https://github.com/mohoomohoo/lights/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/Download%20Lights%20v0.4.0-Standalone%20ZIP%20(67.1%20MiB)-0078D6?style=for-the-badge" height="40" alt="Download Lights v0.4.0"></a>
</p>
