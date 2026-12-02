# Hearthwick

A cozy medieval village builder. This repository only holds the builds; install the launcher once and it keeps the
game up to date by itself.

## Install

**macOS and Linux**: open Terminal and paste

```sh
curl -fsSL https://github.com/slimmii/hearthwick-releases/releases/latest/download/install.sh | sh
```

On macOS this puts *Hearthwick Launcher* in `~/Applications` (Launchpad and Spotlight find it); on Linux it adds
*Hearthwick* to your applications menu.

**Windows**: open PowerShell and paste

```powershell
irm https://github.com/slimmii/hearthwick-releases/releases/latest/download/install.ps1 | iex
```

This adds a *Hearthwick* shortcut to the Start menu and the desktop.

Run the same line again to update the launcher itself. The game updates every time the launcher starts.

## Downloading by hand instead

The [latest release](https://github.com/slimmii/hearthwick-releases/releases/latest) has the launcher for every
platform (`HearthwickLauncher-*.zip`). The builds are not signed with a paid certificate, so a launcher downloaded in
a browser is stopped once:

- **macOS**: open it, then System Settings → Privacy & Security → *Open Anyway*.
- **Windows**: *More info* → *Run anyway*.

After that it never asks again, also not for game updates.
