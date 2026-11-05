# 🔒 Privacy and security

## The short version

- ✅ **No account required, no ads, no telemetry.**
- ✅ Apps come only from **official sources**.
- ✅ Backups **never** contain passwords, cookies, payment data or sign-in sessions.
- ✅ Online features are **off** until you turn them on.

## Where apps come from

| Source | Safety check |
|---|---|
| **winget** | Microsoft's package manager — downloads the publisher's installer and verifies its hash |
| **Microsoft Store** | Installed and updated by the Store; only verified publishers are offered |
| **Publisher's installer** | Used rarely, downloaded from the publisher; its **digital signature** is checked before it runs |
| **Official script** (mods) | The mod project's own install command; you see exactly what runs in the operation details |

SyncSetup never hosts, modifies or repackages an installer.

## Your data stays on your PC

| What | Where |
|---|---|
| Settings, profiles, history | `%APPDATA%\syncsetup` |
| App backups | `%APPDATA%\syncsetup\Sauvegardes` (or the folder you choose) |
| Logs | `%APPDATA%\syncsetup\logs` |

## What SyncSetup connects to

| Service | Why |
|---|---|
| winget sources, Microsoft Store and the package registries you use | Install and update apps |
| GitHub | SyncSetup's own updates |
| Icon services | Only for a logo missing from the built-in pack and the PC |
| Language model provider | **Only if you turn it on** (Settings › Assistant) |
| Your GitHub Gist | **Only if you turn on online backup** |
| GitHub, with the connection you already set up | Only if you connected GitHub: check whether you starred the SyncSetup repository (**My profile › Support SyncSetup**). No extra permission is asked; if your token doesn't allow it, a neutral link is shown instead |

Nothing else — no analytics, no tracking. The **recommendation assistant** (without a language model) and the **Bluetooth battery** readout work entirely on your PC and send nothing.

## What backups never contain

Passwords, cookies, saved payment methods, sign-in tokens and sessions. Items that may hold private browsing data (site permissions, open tabs) are marked **private** and left unticked by default.

## Windows security

- Administrator mode is **optional** and never bypasses Windows' UAC prompt — you approve it once.
- Installers that should run with normal rights are run with normal rights.
- Important startup items and drivers ask for confirmation before being disabled.
- Running programs are never closed without your click.

## SyncSetup's own updates

Each update is downloaded from GitHub and verified (**SHA-512**) before it's installed. You can roll back to any previous version.

When you download the installer yourself, compare its **SHA256** hash with the one published with the release (`SHA256SUMS.txt`): see [Installing SyncSetup](https://github.com/khelyan2k/SyncSetup-releases/wiki/Installing-SyncSetup#verifying-the-download).

## Reporting a security issue

Please don't open a public issue: use GitHub's **private vulnerability reporting** (repository **Security** tab › **Report a vulnerability**), as explained in [SECURITY.md](https://github.com/khelyan2k/SyncSetup-releases/blob/main/SECURITY.md).
