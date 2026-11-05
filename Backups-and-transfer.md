# 💾 Backups and transfer

![Backups](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/08-backups.png)

## What can be backed up

**76 browsers, apps and games**, in four groups:

| Group | Examples |
|---|---|
| **Browsers** | Chrome, Edge, Brave, Firefox, Opera… — bookmarks, preferences, extensions list and settings, search engines, new tab page |
| **Apps** | Discord (and Canary, PTB, Vencord, Equicord, BetterDiscord, Vesktop), Spotify and Spicetify, OBS Studio, Notepad++, ShareX, PowerToys, Thunderbird… |
| **Development** | VS Code, JetBrains IDEs, Windows Terminal, Git, Sublime Text, Zed… |
| **Games** | Minecraft worlds, Steam collections, VALORANT, League of Legends, Rocket League, Fortnite, Roblox settings… |

Apps that aren't installed are shown greyed out, so you know what's covered.

> [!IMPORTANT]
> Backups **never** contain passwords, cookies, payment data or sign-in sessions. Items that could hold private data (site permissions, open tabs) are marked **private** and left unticked by default.

## Making a backup

1. **Backups › New backup**.
2. Use a quick selection (**Recommended**, Everything, Browsers, Apps, Development, Games) or tick what you want, app by app.
3. Optionally give it a name (for example “Before reinstall”), then **Back up the selection**.

Each copied file is read back and compared with the original (SHA-256). A bar shows progress, speed and time left, and **Cancel** leaves nothing behind. A backup cut short (PC off, crash) is never taken for a valid one: it is removed at the next startup. If the disk is short of space, SyncSetup says so before starting.

At the top of the page, the **overview** sums things up: latest backup, count, automatic backup, problems, and **Back up now** with your latest selection.

## Restoring

**Backups › My backups** → choose a backup → **Restore**. You can restore everything or only some items. If an app is open, SyncSetup closes it first and reopens it afterwards. Restoring works on the same PC or **another one**.

A restore is **all or nothing**: the backup is checked again just before, and on any error (locked file, full disk…) or if you cancel, everything goes back to how it was. Once finished, **Undo the restore** (top of the page) puts your previous files back; a file changed since is kept alongside.

## Managing backups

- **Verify** recomputes each file's fingerprint. A damaged backup is flagged and its restore refused. An unreadable or modified manifest is flagged too, with nothing deleted automatically.
- **Compare** two backups shows what changed, file by file.
- **Protect** a backup so it cannot be deleted, by hand or by rotation.
- **Delete** sends it to the Windows Recycle Bin. A drive with no Recycle Bin asks you to confirm a permanent deletion.
- **Copy** to another location: each file is read back after copying.

## Where backups are stored

By default in `%APPDATA%\syncsetup\Sauvegardes`. In **Settings**, add other **locations**: a **OneDrive** folder (or another synced folder) or an external drive keeps your backups safe and available on another PC. Each location shows its real state, free space and number of backups. System folders and folders that are part of what gets backed up are refused.

**Retention**: number of automatic backups kept and maximum age. Your manual backups and those you protect are never removed.

**Retention**: number of automatic backups kept and maximum age. Your manual backups and those you protect are never removed.

## Moving to a new PC

| Step | On the old PC | On the new PC |
|---|---|---|
| 1 | **Settings › Backups › Export all SyncSetup data** — one `.zip` with your settings, profiles and app backups | Install SyncSetup |
| 2 | Copy the `.zip` (USB key, cloud…) | **Import** it and pick what to bring back |
| 3 | | Open your profile → **Install missing** |
| 4 | | **Backups › My backups** → **Restore** |

### Bringing your apps back

After importing the old PC's file, **Bring back the old PC’s apps** compares its list with this PC: already installed (same or another version — never downgraded), to install, official site only, not in the catalogue, impossible. Tick what you want, then install. Progress is saved at every step: if the PC shuts down, a **Migration interrupted** banner lets you **resume** (nothing restarts on its own). A **final report** lists what was installed, what failed (with the reason) and what wasn't installed.

### Coming from another tool

**Profiles › From winget or UniGetUI** reads a `winget export` file (JSON) or a **UniGetUI** bundle (`.ubundle` / JSON). You see which apps are recognised and which aren't in the catalogue, then **Create a profile** and/or **Install the selection**. Nothing is installed without your confirmation. YAML / XML bundles aren't supported.

## Online backup (optional)

Off by default. In **My profile** you can turn on a **secret GitHub Gist**: your apps, packages and, if you want, profiles and settings (one file per PC). Sign in through your browser, with a code, or with a token limited to the *gist* permission.

---

Next: **[[Optimization]] →**
