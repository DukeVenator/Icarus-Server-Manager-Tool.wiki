# Common Issues

## Server does not start

**Symptoms**
- Start button toggles but server immediately exits
- Console shows executable/path errors

**Checks**
1. Verify install folder points to the real Icarus server path.
2. Confirm `IcarusServer-Win64-Shipping.exe` exists.
3. Re-run **Install/Update Server**.

## Graceful stop times out

**Symptoms**
- Stop waits too long, then force-terminates

**What the manager does**
- Sends Ctrl+C first (Windows console signal)
- Tries stdin `quit/exit` fallback
- Falls back to force kill if still running

**Tips**
- Wait for save-related lines in console before restarting.
- Use **Force Kill** only when absolutely needed.

## No one can join server

**Checks**
- Confirm game/query ports in Manager Settings and launch args.
- Open ports in Windows Firewall and router/NAT.
- Ensure no other process is using those ports.

## SteamCMD install/update fails

**Checks**
- Verify internet access.
- Ensure app has write permission to install folder.
- Check manager logs for exact SteamCMD exit details.

## Settings revert or do not apply

**Checks**
- Save both:
  - **Save to INI** (game server config)
  - **Save Manager Options** (manager behavior)
- Confirm the INI path is the expected one for your install.

## Discord webhook messages not appearing

**Checks**
- Enable webhook toggle and event-specific toggles.
- Validate webhook URL format.
- Test one event first (server start/stop) before enabling all.
