# Server Manager Quick Start

Use this for a clean first-time setup of the dedicated server manager.

## Requirements

- Windows machine
- `.NET 8 Desktop Runtime`
- Free disk space for server files
- Internet access for SteamCMD

## 10-Minute First Setup

1. Download the latest manager zip from GitHub releases.
2. Extract and run `IcarusServerManager.exe`.
3. Open **Manager Settings**.
4. Set **Server install folder** (or run **Setup wizard**).
5. Click **Install/Update Server** and wait for completion.
6. Open **Server Settings** and set server name, ports, and game options.
7. Click **Save to INI**.
8. Click **Save Manager Options**.
9. Click **Start Server**.

## First Startup Checklist

- Console shows normal startup lines (no repeated fatal errors).
- Your game/query ports match firewall and router rules.
- If Discord webhook is enabled, test one event first (start/stop).

## Recommended First-Day Defaults

- Keep restart policies conservative until your server is stable.
- Keep logging preset at **Balanced**.
- Do one manual stop/start before enabling automated restarts.
- Create an INI backup before major server setting changes.
