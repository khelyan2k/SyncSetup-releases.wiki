# ❓ FAQ

<details>
<summary><b>Is SyncSetup free?</b></summary>
<br />

Yes, completely — no ads, no premium version, no account required.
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
