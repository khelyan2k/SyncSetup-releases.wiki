# 🔄 Updates

![Updates](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/04-updates.png)

## One list for everything

The **Updates** page gathers updates for your catalogue apps **and** for your packages (winget, Scoop, Chocolatey, pip, npm…). Search, filter (major, minor, patch, source), sort, and select several at once.

- **Update all** updates everything in the list.
- `Ctrl` + `U` checks for updates again from anywhere.

## Clear results

Each operation ends with a plain-language status:

| | Meaning |
|---|---|
| ✅ **Done** | Updated, and the new version was detected on your PC |
| ℹ️ **Already up to date** | Nothing to do — this is information, never an error |
| ⚠️ **Needs attention** | It worked partly, or needs something from you (e.g. a restart) |
| ❌ **Failed** | It didn't work — the reason is explained, with what to try next |

While an update downloads, you see its **live download speed**.

## Several updates at once

SyncSetup runs **several operations at the same time** when they can't get in each other's way (Store apps, portable apps, most modern installers), and the rest one after the other. Two Windows Installer (MSI) setups are never run together. If Windows Installer is busy with something else, SyncSetup waits and tries again by itself.

## An update is blocked by another program

If an app's files are in use — for example OBS holding a virtual camera, or the app itself still running — SyncSetup finds **which program** is holding them and offers **Close and retry**. Nothing is closed without your click.

## Ignoring updates

- **Ignore this version**: you won't be told about it again, but you will about the next one.
- **Ignore this app**: no more update notices for it.
- **Postpone 7 days** (clock button): only this version waits; a newer one (often a fix) is offered right away, and the delay ends by itself.

Ignored and postponed updates are listed at the bottom of the page and can be restored.

## Going back to the previous version

In **Log › History**, a successful update offers **Go back to version X**. SyncSetup first checks that winget still provides that version — if not, it says so. Otherwise it shows the steps (most installers refuse to downgrade, so it's an uninstall then an install), the limits (settings not guaranteed, an app that updates itself will move forward again) and offers to **pin** the version.

## When an app changes installer type (Edge…)

Some updates change the installer technology (for example Microsoft Edge), and winget refuses them as is. SyncSetup then uses, in this order: the **publisher's own updater** (Microsoft Edge Update, Google Update, Brave Update — its digital signature is checked first), the publisher's official installer when known, otherwise it offers **Migrate to the new version** with a confirmation explaining the risk. Nothing is uninstalled without your OK.

## Pending updates reminder

When updates are waiting, SyncSetup can remind you: **at startup**, then **every 2, 4 or 8 hours**, or never. Set it in **Settings › Notifications**.

## Scheduled maintenance

Let SyncSetup do it for you, in **Settings › Scheduled maintenance**:

- check for updates and install them automatically, on an **interval** or a **schedule** (days and time);
- for **all apps**, **all except…** or **only…** the apps you pick;
- optional: **never install a major version change without your OK** (you get a notification to approve it). Browsers, security apps, dated versions (2024 → 2025) and build numbers are not treated as major;
- **security first** (on by default): browsers and security apps are updated as soon as an update is found, without waiting for the schedule;
- **pause** for 1, 7 or 30 days, or until you resume;
- an app that is open is never closed: its update is postponed;
- optional (off by default): a Windows **Task Scheduler** task that opens SyncSetup at maintenance time, with your normal rights. It's removed when you untick the option or uninstall SyncSetup;
- optionally clean up during maintenance;
- **conditions**: only when the laptop is plugged in, and not while other installs are running;
- keep SyncSetup running in the **notification area** when you close its window (on by default) so maintenance keeps working.

## Restart required

If an install or update needs a restart, SyncSetup tells you (window, banner and notification) and can **schedule the restart** — which you can cancel at any time. It never restarts your PC on its own without telling you.

---

Next: **[[Installed apps|Installed-apps]] →**
