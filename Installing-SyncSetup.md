# 📥 Installing SyncSetup

## Requirements

| | |
|---|---|
| **System** | Windows 10 or Windows 11, 64-bit |
| **winget** | Included in Windows 11 and in up-to-date Windows 10 (it's the *App Installer* from the Microsoft Store) |
| **Rights** | A normal Windows account is enough — no administrator rights needed to install SyncSetup |
| **Price** | Free, no account required |

## Install in 3 steps

1. Open the **[latest release](https://github.com/khelyan2k/SyncSetup-releases/releases/latest)** and download **`SyncSetup-Setup-x.y.z.exe`** (under *Assets*).
2. Run it and follow the installer. SyncSetup is installed for your Windows account only.
3. Launch SyncSetup. On first launch it asks for your **performance profile** (see [[Getting started|Getting-started]]).

From then on, SyncSetup **updates itself** — you never need to download it again.

## “Windows protected your PC”

The installer isn't code-signed yet (a code-signing certificate is expensive for a free project), so Microsoft SmartScreen may show a blue window the first time.

1. Click **More info**.
2. Check that the publisher line shows the SyncSetup installer you just downloaded.
3. Click **Run anyway**.

This warning only appears for the installer. It doesn't mean anything was found in the file — SmartScreen simply doesn't know new, unsigned programs yet.

## My antivirus flags SyncSetup

Some antivirus engines use *heuristics* (educated guesses) rather than real signatures. SyncSetup's backup feature reads the folders where browsers store their settings — exactly the folders a password stealer would look at — so a heuristic engine can mistake it for one. That's a **false positive**: SyncSetup never copies passwords, cookies or sign-in sessions (see [[Privacy and security|Privacy-and-security]]).

What you can do:

- Download SyncSetup **only** from this GitHub page.
- Report the false positive to your antivirus vendor (most have a free submission form — Kaspersky: [opentip.kaspersky.com](https://opentip.kaspersky.com)).
- [Open an issue](https://github.com/khelyan2k/SyncSetup-releases/issues) with the detection name, so it can be followed up.

## Updating SyncSetup

SyncSetup checks for its own updates. In **Settings › Updates and versions** you choose whether updates are installed automatically, only offered, or turned off. Every download is verified (SHA-512) before it's installed, and you can go back to any previous version from the same page.

## Uninstalling

**Windows Settings › Apps › Installed apps › SyncSetup › Uninstall.**

Your settings and backups stay in `%APPDATA%\syncsetup` so nothing is lost if you reinstall. Delete that folder if you want to remove everything.

---

Next: **[[Getting started|Getting-started]] →**
