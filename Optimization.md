# ⚡ Optimization

![Optimization](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/en/07-optimization.png)

## Optimize now

One button that does what well-known PC optimizers do — and shows you everything before it acts:

- **Background programs**: SyncSetup knows hundreds of programs and sorts what's running into *can be closed* (Windows background apps, crash reporters, manufacturers' helpers, updaters…) and *must stay open* (drivers, antivirus, anti-cheat, sync clients…).
- **Open apps** you're not using are **suggested**, never forced — they're closed normally, like clicking ✕, so nothing is lost.
- Programs that **restart by themselves** after being closed are detected and reported.
- **Memory** is freed, and the gain is **measured**, not estimated.
- **Clean-up**: temporary files, DNS cache, crash reports, shader cache.
- **Performance mode** for Windows' power plan.

The **health score** is based on real measurements of your PC, with live statistics and a history of past optimizations.

## Startup apps

The **Startup** tab lists everything that launches with Windows — for your account **and** for all users of the PC — with its impact. Disable what you don't need.

Items that matter (drivers, audio, antivirus, anti-cheat like Riot Vanguard, sync tools…) show a **warning** and ask for confirmation before being disabled, so you don't break something by accident.

## Processes

See what's running and how much memory it uses, and close what you choose.

## Hardware

The **Hardware** page shows your components (processor, graphics card, memory, disks…), your **drivers**, and any **problems Windows reports** about a device.

- USB and Bluetooth devices are shown **by their real name** (the one the device reports, e.g. “ROCCAT Kain 120” rather than “USB Input Device”), one line per physical device. Where the name comes from is shown (device, Windows, or generic when nothing better is known). Hubs, controllers and Windows' internal Bluetooth nodes are hidden.
- **Bluetooth battery**: for devices that report their battery to Windows (many headsets, speakers, mice), the level, connection and time of reading. Many devices (some controllers, mice) don't report it: SyncSetup then says **Battery unavailable** — it never guesses. A device that's off shows its **last known value** with its date. Readings happen while the page is open (every minute); in the background only every 10 minutes and only if alerts are on and a device has ever reported a level.
- **Low battery alerts**: a notification when a device drops below a threshold (20 % and 10 % by default, change them in **Settings › Notifications**), once per threshold until the device is recharged.

---

Next: **[[Settings and personalization|Settings-and-personalization]] →**
