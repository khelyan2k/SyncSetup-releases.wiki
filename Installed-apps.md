# 🖥️ Installed apps

![App page](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/03-app-details.png)

## What SyncSetup detects

The **Installed** page lists everything on your PC that SyncSetup recognises:

- apps installed by SyncSetup **or by any other means** (installer, Store, another tool) — changes made outside SyncSetup are picked up automatically;
- **portable apps** (for example dropped on the Desktop);
- games installed by **Steam, Epic Games, Riot**… ;
- Microsoft Store apps.

Missing something you just installed? Press **F5** to scan the PC again.

## Actions on an app

| Action | What happens |
|---|---|
| **Update** | Installs the latest version (or the channel/version you chose) |
| **Repair** | Asks the installer to repair the app's files; for mods, re-applies the mod |
| **Launch** | Opens the app (Start menu shortcut, Steam, Store app…). Shown only when SyncSetup finds a safe entry point — never an installer or uninstaller |
| **Uninstall** | Removes the app with its official uninstaller (silently when possible), then checks it's really gone |
| **Open folder / website** | Quick links from the app page |

Apps that must be run with normal rights (some refuse administrator mode) and apps installed only for your account are automatically handled with your normal rights, even if SyncSetup runs as administrator.

**Games from a launcher** (Riot games, Steam games) are uninstalled **through their launcher**, the way the publisher intends.

## Uninstall checks (no false “failed”)

Some uninstallers finish their work a few seconds after they return. SyncSetup therefore checks for up to 45 seconds before concluding:

| Status | Meaning |
|---|---|
| **Checking… (n s)** | The uninstaller has finished; SyncSetup is waiting for Windows to catch up |
| **Uninstalled (verified)** | Windows no longer lists the app |
| **Not confirmed** (orange) | Windows no longer lists it, but a file or winget still does — **Recheck** later |
| **Failure confirmed** | The app is still installed: the reason and what to do are shown |

## Uninstalling several apps

**Installed › Select**: tick apps (or **Select all**), then **Uninstall**. A **summary** comes first, before anything happens: the method for each app (silent, through its launcher, visible script), the ones that will ask a question, need administrator rights or may need a restart, and the ones that can't be uninstalled (skipped, with the reason). Uninstalls always run **one at a time**, each one checked as above.

## Other programs

The **Other programs** tab shows everything Windows knows about that isn't in the catalogue — drivers' control panels, launchers, anti-cheat software, old tools… You can uninstall any of them with **their own official uninstaller**.

> [!TIP]
> This is the easiest way to remove things like Riot Vanguard or a manufacturer's utility you no longer use.

## Close and retry

When an update or uninstall fails because a file is in use, SyncSetup identifies the program holding it (using Windows' own Restart Manager) and offers **Close and retry**. You decide; nothing is closed without asking.

---

Next: **[[Packages and profiles|Packages-and-profiles]] →**
