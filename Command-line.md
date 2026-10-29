# ⌨️ Command line

For advanced users: list apps, check for updates, install or update, export and import a profile or a list. Operations go through the same queue as the app (checked on the PC, explained when they fail).

## Running it

`syncsetup.cmd` is installed next to `SyncSetup.exe` (by default `%LOCALAPPDATA%\Programs\SyncSetup`). From the Command Prompt or PowerShell:

```bat
"%LOCALAPPDATA%\Programs\SyncSetup\syncsetup.cmd" help
```

The folder isn't added to the `PATH` (nothing in Windows is changed); to just type `syncsetup`, add it to your account's `PATH` yourself.

## Commands

| Command | What it does |
|---|---|
| `syncsetup list [--installed] [--json]` | Catalogue apps (or installed ones only), with the installed version |
| `syncsetup search <text> [--json]` | Search by name, publisher, ID or winget ID |
| `syncsetup updates [--json]` | Scans the PC and lists available updates |
| `syncsetup install <id> [<id>…]` | Installs catalogue apps (IDs from `list` / `search`) |
| `syncsetup update <id> [<id>…]` or `--all` | Updates |
| `syncsetup export-profile <name> <file>` | Exports a profile (`.syncsetup`) |
| `syncsetup import-profile <file> [--install]` | Imports a profile; `--install` installs the missing apps |
| `syncsetup import-list <file> [--install]` | Imports a `winget export` (JSON) or a UniGetUI bundle (`.ubundle` / JSON) as a profile; `--install` installs what's missing |

Options: `--json` (JSON output), `--quiet` (errors only), `help`. Messages follow the language chosen in SyncSetup.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Error (unreadable file…) |
| 2 | Wrong command |
| 3 | Unknown app or profile, or no search result |
| 4 | At least one install or update failed (details shown) |
| 5 | SyncSetup is open: commands that change things (`install`, `update`, `import-…`) are refused |

## Rules

- Commands that change things are refused while SyncSetup is open (notification area included): never two operation queues at once.
- No administrator rights are requested; an installer that needs them shows the Windows prompt itself.
- `import-…` never uninstalls or downgrades anything.

## Examples

```bat
syncsetup search vlc
syncsetup install vlc 7zip
syncsetup updates --json > updates.json
syncsetup update --all --quiet
syncsetup import-list "%USERPROFILE%\Desktop\winget-export.json" --install
```

---

Next: **[[Privacy and security|Privacy-and-security]] →**
