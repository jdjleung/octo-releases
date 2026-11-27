# octo

octo is a personal desktop app for goals and school work: a calendar, goals, to-dos, habits, notes and more, in one window on Windows.

This repo only holds the installers. Get the newest one from **[Releases](https://github.com/jdjleung/octo-releases/releases/latest)**.

## Install

1. Open **[the latest release](https://github.com/jdjleung/octo-releases/releases/latest)** and download `octo-Setup-<version>.exe` (under Assets).
2. Run it. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**. (octo isn't signed with a paid certificate, so Windows doesn't know it yet.)
3. octo installs for your Windows account only (no admin needed), adds itself to the Start menu and opens.

If octo was already running (for example a copy you started some other way), quit it first: right-click the octo icon in the tray (bottom-right, near the clock) and choose **Quit octo**.

## Updates

octo updates itself. It checks this repo when it starts and every 6 hours, and downloads a new version in the background. A card says when it's ready; it installs the next time octo quits. To update straight away, right-click octo in the tray and choose **Restart to update**.

## Your data

Everything octo keeps stays on your PC, in the `octo` folder in your user folder (`%USERPROFILE%\octo`, for example `C:\Users\you\octo`). Installing, updating and uninstalling never touch it. octo also keeps a daily copy of each profile for the last 7 days, in `%USERPROFILE%\octo\backups`. (Before v0.1.3 it was in `%APPDATA%\octo`; octo moves it over by itself.)

Closing the window keeps octo running in the tray, so reminders still reach you. To stop it, right-click the tray icon and choose **Quit octo**.

## Agents (optional)

octo comes with an MCP server, so AI agents such as Claude Code can read and change your goals, to-dos, events and more. It runs from the installed app; you don't need Node or anything else. To connect Claude Code once, for every folder, run this in PowerShell:

```powershell
claude mcp add octo -s user -e ELECTRON_RUN_AS_NODE=1 -- "$env:LOCALAPPDATA\Programs\octo\octo.exe" "$env:LOCALAPPDATA\Programs\octo\resources\mcp-server.mjs"
```

It keeps working through updates. Agents use whichever profile is open in octo, and never one that has a password.

## Uninstall

Uninstalling first shows octo's goodbye screen: Keep octo cancels, Erase octo goes ahead.
Settings > Apps > Installed apps > octo > Uninstall. Your data in `%USERPROFILE%\octo` stays; delete that folder too if you want it gone.
