# ❓ FAQ

<details>
<summary><b>Is SyncSetup free?</b></summary>
<br />

Yes, completely — no ads, no premium version, no account required. If you’d like to support it: a ⭐ on [GitHub](https://github.com/khelyan2k/SyncSetup-releases) or [☕ Ko-fi](https://ko-fi.com/syncsetup).
</details>

<details>
<summary><b>How is it different from winget, UniGetUI or Ninite?</b></summary>
<br />

SyncSetup uses winget under the hood, like UniGetUI, and covers the whole Ninite list. On top of that it checks every result, explains errors in plain words, backs up and restores your apps' settings, moves your setup to a new PC, and helps keep your PC clean and fast.
</details>

<details>
<summary><b>Is it safe?</b></summary>
<br />

Apps come from their official source (winget, Microsoft Store, or the publisher's signed installer), nothing is repackaged, and backups never contain passwords or cookies. See [[Privacy and security|Privacy-and-security]].
</details>

<details>
<summary><b>Do I need to run it as administrator?</b></summary>
<br />

No. Optional administrator mode avoids repeated Windows prompts when you install many apps. See [[Settings and personalization|Settings-and-personalization]].
</details>

<details>
<summary><b>Can I use it on several PCs?</b></summary>
<br />

Yes. Use profiles, the full export, or the optional online backup to bring your apps and settings from one PC to another. See [[Backups and transfer|Backups-and-transfer]].
</details>

<details>
<summary><b>Will it install an app I didn't ask for?</b></summary>
<br />

No. The only extra installs are **required dependencies** of an app you chose (for example a .NET runtime), and they're shown on the app's page beforehand.
</details>

<details>
<summary><b>Can I go back to an older version of an app?</b></summary>
<br />

Yes, when the version is published on winget: open the app's page → versions. You can also pin a version to stop updates.
</details>

<details>
<summary><b>Can I go back to an older version of SyncSetup?</b></summary>
<br />

Yes: **Settings › Updates and versions › Version history**.
</details>

<details>
<summary><b>An app I want isn't in the catalogue</b></summary>
<br />

Look for it on the **Packages** page (thousands of winget apps). You can also [suggest it in an issue](https://github.com/khelyan2k/SyncSetup-releases/issues).
</details>

<details>
<summary><b>Does it work on Windows 7 or 8, or on ARM PCs?</b></summary>
<br />

SyncSetup supports Windows 10 and 11, 64-bit (x64).
</details>

<details>
<summary><b>Where are my data and backups?</b></summary>
<br />

In `%APPDATA%\syncsetup` (backups in `%APPDATA%\syncsetup\Sauvegardes`, or the folder you choose).
</details>

<details>
<summary><b>Why “Beta” in front of old versions in What's new?</b></summary>
<br />

Versions before 2.8.0 were beta releases that were never published on GitHub.
</details>

<details>
<summary><b>Does every feature work for every app?</b></summary>
<br />

**Install, update and uninstall** work for the whole catalogue. Other features depend on the app:

| Feature | Available when… |
|---|---|
| Choosing a version, going back to the previous one | winget still provides that version |
| Repair | the app's installer offers it |
| Silent install / uninstall | the installer allows it (otherwise its window opens; the app page says so) |
| **Launch** button | SyncSetup finds a safe entry point (never an installer or uninstaller) |
| Microsoft Store edition | the publisher also publishes it in the Store (23 apps) |
| Mods | Spotify (Spicetify) and Discord (Vencord, Equicord, BetterDiscord) |
| Battery level | the Bluetooth device reports it to Windows |

Each app's **Technical sheet** shows what's possible.
</details>

<details>
<summary><b>Does the assistant use online AI?</b></summary>
<br />

No. The [[Recommendation assistant|Recommendation-assistant]] is rule-based and runs entirely on your PC, offline. Nothing is sent.
</details>

<details>
<summary><b>How can I check that my download wasn't altered?</b></summary>
<br />

Compare its SHA256 hash with the one in the release's `SHA256SUMS.txt`: see [Installing SyncSetup](https://github.com/khelyan2k/SyncSetup-releases/wiki/Installing-SyncSetup#verifying-the-download).
</details>
