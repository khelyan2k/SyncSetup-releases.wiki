# 📦 Catalogue and installing apps

![Catalogue](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/02-catalog.png)

## The catalogue

**478 hand-picked apps**, each with a description, rating, publisher and official links, sorted into 40 categories and 7 groups: Internet and communication (browsers, messaging, VPNs, cloud storage…), Media and creation (films and series, music, video editing, streaming, photos, 3D…), Work and study (office, PDF, notes, AI…), Games (games, launchers, gamer tools, emulation, mods), Development (tools, components and runtimes) and System and security (antivirus, passwords, drivers, peripherals, files, drives…).

- **Search** with `Ctrl` + `F` (accents don't matter).
- **Filter** by group (Internet and communication, Media and creation, Work and study, Games, Development, System and security), then by one of its categories — 40 in all, each with its number of apps; an app can sit in several (OBS: streaming and video editing). Also filter by state (installed, not installed, update available…), and switch between grid and list.
- **Search** also finds apps by category: “torrent”, “VPN”, “editing”.
- Click a card to open the **app page**: details, dependencies, versions, links.
- The **Technical sheet** of the app page shows its source (winget ID, Store, publisher's site…), whether a silent install is possible, the installer type, the download host, the published SHA-256 hash, the licence and the date SyncSetup last verified the entry. What isn't known isn't shown.
- Installed apps have a **Launch** button when SyncSetup finds a safe way to open them.

## Alternatives

The **Alternatives** filter lists free or open-source equivalents of paid apps (GIMP for Photoshop, LibreOffice for Microsoft Office…), with sub-filters (free, open source, lightweight…). Their card shows **“Replaces …”**, and the paid app's page lists its alternatives with the price found and its source. Prices change: check the publisher's site before buying anything.

## Where apps come from

SyncSetup never hosts or repackages installers. Each app is installed:

| Source | How |
|---|---|
| **winget** | Microsoft's package manager — downloads the publisher's own installer and checks its hash |
| **Microsoft Store** | For apps published there, when you prefer the Store edition |
| **Publisher's installer** | In rare cases, downloaded from the publisher and **checked for a valid digital signature** before it runs |
| **Official script** | Mods (Spicetify, BetterDiscord…) use their project's own install command |

Every result is **checked afterwards**: an app is reported as installed only once SyncSetup has detected it on your PC.

## Official site or Microsoft Store

23 apps exist both from the publisher and from the Microsoft Store (verified publisher). When you install one, SyncSetup asks which edition you want, and can remember your choice (**Settings › Updates and versions › Software installation**). The Store edition is detected even if you installed it yourself.

## Versions and channels

On an app page you can:

- pick a **channel** — stable, beta, nightly, ESR, LTS… (the most stable one is recommended);
- install a **specific version** published on winget, including an older one;
- **pin** a version so it's never updated.

## Dependencies

Some apps need others (a .NET runtime, Visual C++…). The app page shows them as **required**, **recommended** or **optional**, with their state. Required dependencies are installed first, automatically.

## Mods

The **Mods** category adds features to apps you already have:

| Mod | For |
|---|---|
| **Spicetify** | Spotify — themes, extensions, Marketplace |
| **Vencord**, **Equicord**, **BetterDiscord** | Discord — plugins and themes |

After a Spotify or Discord update the mod is usually removed by the app itself. SyncSetup notices it and offers **Repair** (runs in the background). Tick **“Reapply automatically after a Spotify / Discord update”** on the mod's page and it's done for you.

> [!WARNING]
> Client mods are not approved by Spotify or Discord. Use them at your own risk.

## Web shortcuts

A few services have no Windows app (YouTube, Messenger, HBO Max…). For those, SyncSetup creates a clearly labelled **web shortcut** (`Name (web)`) in the Start menu and on the desktop. Nothing is installed.

## Several installs at once

You can queue as many operations as you want. SyncSetup runs **several at the same time when it's safe** (Store apps, portable apps, most modern installers) and keeps the others in order — it never runs two Windows Installer (MSI) setups together, because Windows doesn't allow it.

---

Next: **[[Updates]] →**
