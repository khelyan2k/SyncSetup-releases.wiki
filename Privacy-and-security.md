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
| Icon services | App icons in the catalogue |
| Your GitHub Gist or SyncSetup account | **Only if you turn on online backup** |

Nothing else — no analytics, no tracking.

## What backups never contain

Passwords, cookies, saved payment methods, sign-in tokens and sessions. Items that may hold private browsing data (site permissions, open tabs) are marked **private** and left unticked by default.

## Windows security

- Administrator mode is **optional** and never bypasses Windows' UAC prompt — you approve it once.
- Installers that should run with normal rights are run with normal rights.
- Important startup items and drivers ask for confirmation before being disabled.
- Running programs are never closed without your click.

## SyncSetup's own updates

Each update is downloaded from GitHub and verified (**SHA-512**) before it's installed. You can roll back to any previous version.

## Reporting a security issue

Please contact **`.khelyan`** on Discord rather than opening a public issue.
