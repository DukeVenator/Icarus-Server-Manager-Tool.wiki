# Setup Guide

Use this for a clean first-time setup.

## Requirements

- Windows machine
- `.NET 8 Desktop Runtime`
- Disk space for server files
- Internet access for SteamCMD download/update

## Install the manager

1. Download the latest release zip from:
   `https://github.com/DukeVenator/Icarus-Server-Manager-Tool/releases/latest`
2. Extract to a folder of your choice.
3. Run `IcarusServerManager.exe`.

## First-time configuration

1. Open **Manager Settings**.
2. Set your **Server install folder**.
3. Click **Install/Update Server** and wait for completion.
4. Open **Server Settings** and configure server name, ports, and other options.
5. Click **Save to INI**.
6. Click **Save Manager Options**.
7. Click **Start Server**.

## Verify startup

- Check the **Console** tab for normal startup logs.
- Confirm ports match your firewall/router rules.
- If using automation or webhooks, test each toggle one at a time.

## Recommended first-day defaults

- Keep restart policies conservative until stable.
- Keep logging preset at **Balanced**.
- Enable auto-scroll in console.
- Use the dark theme (default) for readability.
