# 🧰 Packages and profiles

## Packages

![Packages](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/06-packages.png)

Beyond the catalogue, the **Packages** page gives you access to **11 package managers** from one place:

| Manager | Typical use |
|---|---|
| **WinGet** | Windows apps (thousands of them) |
| **Scoop**, **Chocolatey** | Windows apps and command-line tools |
| **pip** | Python libraries |
| **npm**, **Bun** | JavaScript packages |
| **Cargo** | Rust tools |
| **.NET Tool** | .NET command-line tools |
| **Windows PowerShell**, **PowerShell 7** | PowerShell modules |
| **vcpkg** | C/C++ libraries |

Search, install, update and uninstall — one at a time or in bulk. Managers that aren't installed on your PC are simply shown as unavailable.

**Per-package options** (remembered for its future updates): version, pre-releases, architecture, scope (you / all users), custom parameters, install folder, run as administrator, interactive install, skip integrity check.

## Profiles

A **profile** is a list of apps you want together — “Gaming PC”, “Work laptop”, “Family PC”…

- Create one with the **wizard**: start from a template or pick apps visually, choose an icon and colour.
- **Install missing** apps of a profile in one click — perfect for a new PC.
- **Update** all apps of a profile, **duplicate** it, **export** it as a `.syncsetup` file to share it or keep it.
- **From winget or UniGetUI**: turn a `winget export` file or a UniGetUI bundle into a profile (see [[Backups and transfer|Backups-and-transfer]]).
- Optional: sync your profiles through your SyncSetup account or GitHub Gist (see [[Backups and transfer|Backups-and-transfer]]).

---

Next: **[[Backups and transfer|Backups-and-transfer]] →**
