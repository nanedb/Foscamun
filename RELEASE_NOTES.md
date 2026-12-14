# Foscamun v2.0.3

**Release Date**: 2026-12-14

> **New interface.** The previous interface stays available as **v1.3.0 — old interface**. Both use the same database, so you can try them side by side.

## 🎉 What's New

### 🗣️ Moderated Caucus
- New **Moderated Caucus** button on the session page (under Start/Pause): click it to switch the page to a moderated caucus, click it again to go back
- The title **Moderated Caucus** appears above *Now speaking*
- The available and speakers lists work as usual, but **the clock keeps running when the speaker changes**: it measures the whole caucus
- The time can be set **up to 2 hours**: type `45` for 45 minutes, `120` for two hours, or `1:30`; `−` / `+` change it by 1 minute
- Entering or leaving the caucus stops the clock and puts it back to the set time

### ⚠️ Warn
- The **Warn** button has moved under the **Warnings** list, just above **Remove Warning**

Everything else is as in [v2.0.2](https://github.com/nanedb/Foscamun/releases/tag/v2.0.2) (timer with Reset and typed speaking time), [v2.0.1](https://github.com/nanedb/Foscamun/releases/tag/v2.0.1) (Windows installer, automatic updates) and [v2.0.0](https://github.com/nanedb/Foscamun/releases/tag/v2.0.0) (new interface).

## 💾 Download

| Package | System |
|---|---|
| **Foscamun-Setup-win-x64-v2.0.3.exe** | Installer — Windows 10/11 64-bit (recommended) |
| **Foscamun-Setup-win-x86-v2.0.3.exe** | Installer — Windows 10/11 32-bit |
| **Foscamun-Setup-win-arm64-v2.0.3.exe** | Installer — Windows on ARM |
| **Foscamun-win-x64-v2.0.3.zip** | Portable — Windows 10/11 64-bit |
| **Foscamun-win-x86-v2.0.3.zip** | Portable — Windows 10/11 32-bit |
| **Foscamun-win-arm64-v2.0.3.zip** | Portable — Windows on ARM |

## 📥 Installation

**Installer**: run `Foscamun-Setup-…exe` and follow the steps. If Windows shows "Windows protected your PC" (the installer is not signed with a paid certificate), click **More info → Run anyway**.

**Portable**: extract the ZIP to a user folder (Desktop, Documents, USB drive…) — not `C:\Program Files\` — and run `Foscamun.exe`.

## 🔄 Upgrading

Versions 2.0.0 to 2.0.2 offer this update at startup. Your data in `%LocalAppData%\Foscamun\` is never touched by installing, updating or uninstalling.

The SHA256 checksums of all packages are in `SHA256SUMS.txt`.
