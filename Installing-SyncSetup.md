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
3. Launch SyncSetup. On first launch it asks for your **performance profile**, then offers a short **tutorial** (see [[Getting started|Getting-started]]).

From then on, SyncSetup **updates itself** — you never need to download it again.

## What the installer asks

| Page | What it does |
|---|---|
| **Language** | French or English. Remembered: the next installer, the uninstaller and SyncSetup itself use the same language. |
| **Terms of use** | The [terms](https://github.com/khelyan2k/SyncSetup-releases/blob/main/CONDITIONS_UTILISATION.md#english) (also in SyncSetup › About). |
| **Folder** | Where to install (your user folder by default). |
| **Administrator rights** (optional, unticked) | Lets SyncSetup run installers without a Windows prompt each time. Without it, Windows asks only when an installer needs it. |
| **Finish** | Ticked by default: launch SyncSetup, start with Windows, Desktop shortcut, Start menu shortcut. Untick what you don't want — you can change it later in **Settings › Startup and shortcuts**, and a shortcut you removed doesn't come back with updates. |

For IT admins, a silent install accepts `/S --ss-desktop=0|1 --ss-startmenu=0|1 --ss-startup=0|1`.

## Already installed?

Running the installer again shows the installed version and offers to:

- **Upgrade** (or reinstall / install an older version, depending on the file you run),
- **Repair**: copies all application files again, restores the shortcuts you chose, then SyncSetup repairs its data, settings, scheduled tasks and Windows integration — **nothing is erased**,
- **Check for an update** (opens SyncSetup, which looks for one),
- **Uninstall** (see below).

## Verifying the download

Every release lists the **SHA256** hash of each file, in `SHA256SUMS.txt` and in the “Integrity check” section of its notes. To check your file, in PowerShell:

```powershell
Get-FileHash .\SyncSetup-Setup-x.y.z.exe -Algorithm SHA256
```

or in the Command Prompt:

```bat
certutil -hashfile SyncSetup-Setup-x.y.z.exe SHA256
```

The two hashes must be identical. SyncSetup's own automatic updates do this check by themselves (SHA-512).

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

After an update, a **What’s new** window lists the changes of the new version, **once**, on the first launch (never after a first install). All notes stay on the **What’s new** page.

## Uninstalling

**Windows Settings › Apps › Installed apps › SyncSetup › Uninstall** (or run the installer again). You choose:

- **Keep my data** (default): the application, its shortcuts, startup entry and scheduled tasks are removed; your settings, profiles, history and backups stay for a reinstall.
- **Remove everything**: also deletes `%APPDATA%\syncsetup`, `%LOCALAPPDATA%\syncsetup-updater` and SyncSetup's registry settings, after a confirmation (default answer: No). A box lets you **keep your app backups**. A backup folder you chose elsewhere, your installed apps and other programs' data are never touched.

---

Next: **[[Getting started|Getting-started]] →**
