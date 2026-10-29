# 🎨 Settings and personalization

![Themes](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/09-themes.png)

Open **Settings** with `Ctrl` + `,`.

## Appearance

| Tab | What you can change |
|---|---|
| **Themes and colours** | 16 themes (dark, light, OLED, high contrast…), accent colour, your own themes — export and share them as `.synctheme` files |
| **Components** | The look of buttons, cards, lists… |
| **Layout and animations** | Density, animations, and the **performance profile** (Performance · Normal · Visual / Comfort) |
| **Accessibility** | High contrast, stronger keyboard focus, reduced animations |
| **Language · Language** | **English** or **French** — interface, catalogue, release notes, Windows notifications, menus and dialogs |

## Notifications

A notification centre inside the app, plus Windows notifications. Choose **which kinds** you want, set **quiet hours**, and set the **pending updates reminder** (at startup, every 2, 4 or 8 hours, or off).

**Low battery (Bluetooth)**: alert thresholds for devices that report their battery to Windows (20 % and 10 % by default, up to four thresholds between 1 and 95 %). See [Optimization › Hardware](https://github.com/khelyan2k/SyncSetup-releases/wiki/Optimization#hardware).

**Battery bubbles (Bluetooth)**: show them, grouped or one per device, and choose the devices. See [Optimization › Bluetooth](https://github.com/khelyan2k/SyncSetup-releases/wiki/Optimization#bluetooth).

## Updates and versions

- **Software installation**: official site or Microsoft Store by default; installs, updates and uninstalls **silent** (default) or **with the installer's window** so you pick its options yourself. Automatic maintenance always stays silent.
- **SyncSetup updates**: installed automatically, only offered, or off.
- **Version history**: install any previous version of SyncSetup — your data is backed up first.

## Scheduled maintenance

Automatic update checks and installs, on an interval or a schedule. See [[Updates]].

## Account

Optional online backup to a secret GitHub Gist. See [[Backups and transfer|Backups-and-transfer]].

## Import / export

Export or import **just the settings**, **everything**, or a selection — with a preview before anything is applied. **Export all SyncSetup data** creates one `.zip` with your whole configuration and app backups.

## Startup and shortcuts

Start SyncSetup with Windows, keep it in the notification area when you close the window, Desktop and Start menu shortcuts (the choices made in the installer, changeable here), and the **tutorial** (start it again or resume where you left it).

## Administrator rights

By default SyncSetup runs with your normal rights and Windows asks when an installer needs more. Turn on administrator mode to confirm **once** (SyncSetup then starts through a Windows scheduled task) and avoid repeated prompts. It never bypasses Windows' security prompt — you approve it.

## System

Version information, diagnostics, and **SyncSetup maintenance**:

- **Repair SyncSetup** — checks and fixes its data, settings, files, caches, winget and Windows integration.
- **Reset SyncSetup** — back to default settings, or erase all data (a backup is made first).
- **Component status** — the real state of each part of SyncSetup (Windows and PowerShell, catalogue, winget, updates, Bluetooth…), with the reason and **Check again**. If an essential part is down, a **Degraded operation** banner says so.
- **Recommendation assistant** — show or hide its bubble, reset its position, keep or not the history of your questions (stored on this PC only), and clear it. See [[Recommendation assistant|Recommendation-assistant]].

## Keyboard shortcuts

Press **F1** in the app for the full list.

| Shortcut | Action |
|---|---|
| `Ctrl` + `1` … `9` | Dashboard, Catalogue, Installed, Updates, Packages, Profiles, Hardware, Optimization, Backups |
| `Ctrl` + `,` | Settings |
| `Ctrl` + `J` | Log |
| `F5` | Scan the PC |
| `Ctrl` + `U` | Check for updates |
| `Ctrl` + `F` | Search in the page |
| `Esc` | Close a window or menu; clear the search |
| `Ctrl` + `+` / `-` / `0` | Zoom in / out / reset |
| `F11` | Full screen |

---

Next: **[[Troubleshooting]] →**
