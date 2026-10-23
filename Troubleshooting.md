# 🛠️ Troubleshooting

Start with the **Log** page (`Ctrl` + `J`): every operation is recorded there with its details. Log files are in `%APPDATA%\syncsetup\logs`.

<details>
<summary><b>“Windows protected your PC” when I run the installer</b></summary>
<br />

The installer isn't code-signed yet. Click **More info → Run anyway**. Details in [[Installing SyncSetup|Installing-SyncSetup]].
</details>

<details>
<summary><b>My antivirus detects SyncSetup (e.g. “HEUR:Trojan-PSW…”)</b></summary>
<br />

It's a heuristic false positive caused by the backup feature reading browser settings folders. SyncSetup never copies passwords or cookies. Download it only from this GitHub page and report the false positive to your antivirus vendor. Details in [[Installing SyncSetup|Installing-SyncSetup]].
</details>

<details>
<summary><b>“winget was not found on this system”</b></summary>
<br />

winget comes with **App Installer**. Install or update **App Installer** from the Microsoft Store, then restart SyncSetup. On Windows 11 it's already there — running Windows Update usually fixes it.
</details>

<details>
<summary><b>An update or uninstall fails because a file is in use</b></summary>
<br />

Use **Close and retry**: SyncSetup shows which program is holding the files (for example OBS, a game launcher, or the app itself) and closes it only if you agree. See [[Installed apps|Installed-apps]].
</details>

<details>
<summary><b>Windows Installer is busy with another installation</b></summary>
<br />

Windows Installer can only run one setup at a time (Windows Update may be using it). SyncSetup waits and tries again by itself — just let it finish.
</details>

<details>
<summary><b>An app I installed doesn't appear in “Installed”</b></summary>
<br />

Press **F5** to scan the PC again. If it's a portable app or a game, check that it's in its usual folder. Some apps can't be detected reliably — their page says so.
</details>

<details>
<summary><b>Spicetify or BetterDiscord stopped working</b></summary>
<br />

A Spotify or Discord update removes the mod. Click **Repair** on the mod's page, or tick **“Reapply automatically after a Spotify / Discord update”** so it's done for you.
</details>

<details>
<summary><b>An installer refuses to run as administrator</b></summary>
<br />

SyncSetup automatically runs those installers (and apps installed only for your account) with your normal rights. If it still fails, try with administrator mode off (**Settings › Administrator rights**).
</details>

<details>
<summary><b>An app asks for a restart</b></summary>
<br />

SyncSetup shows a banner and can schedule the restart for later. You can cancel a scheduled restart at any time.
</details>

<details>
<summary><b>SyncSetup itself behaves strangely</b></summary>
<br />

**Settings › System › Repair SyncSetup** checks and fixes its data, settings, files, caches and winget. As a last resort, **Reset SyncSetup** (a backup is made first).
</details>

## Still stuck?

[Open an issue](https://github.com/khelyan2k/SyncSetup-releases/issues) with:

1. what you did and what you expected;
2. the error message (a screenshot helps);
3. the matching lines from the **Log** page;
4. your SyncSetup version (bottom-left of the window) and Windows version.

Or ask on Discord: **`.khelyan`**.
