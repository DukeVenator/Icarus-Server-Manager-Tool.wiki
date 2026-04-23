# Common Issues

This page covers common problems for both Server Manager and Prospect Editor.

## Server Manager: server does not start

**Symptoms**
- Start button toggles but server immediately exits.
- Console shows executable/path errors.

**Checks**
1. Verify install folder points to the real Icarus server path.
2. Confirm `IcarusServer-Win64-Shipping.exe` exists.
3. Re-run **Install/Update Server**.

## Server Manager: graceful stop times out

**Symptoms**
- Stop waits too long, then force-terminates.

**What the manager does**
- Sends Ctrl+C first.
- Tries stdin `quit/exit`.
- Falls back to force kill if still running.

**Tips**
- Wait for save-related lines in console before restart.
- Use **Force Kill** only when required.
- Increase graceful timeout if your server takes longer to flush.

## Server Manager: players cannot join

**Checks**
- Confirm game/query ports in manager settings and launch args.
- Open ports in Windows Firewall and router/NAT.
- Ensure no other process is using those ports.

## Server Manager: SteamCMD install/update fails

**Checks**
- Verify internet access.
- Ensure write permission to install folder.
- Check manager logs for SteamCMD exit details.

## Server Manager: settings do not persist

**Checks**
- Save both:
  - **Save to INI** (game server config)
  - **Save Manager Options** (manager behavior)
- Confirm INI path is expected for your install.

## Server Manager: Discord webhook messages missing

**Checks**
- Enable webhook and event-specific toggles.
- Validate webhook URL.
- Test one event (start/stop) before enabling all.

## Prospect Editor: file saves but game behavior is broken

**Checks**
- Restore from backup and retry with smaller edits.
- Confirm all required values are valid (members, mounts, metadata).
- Avoid recorder-level changes unless you know the field semantics.

## Prospect Editor: mount swap caused unexpected talent changes

**Checks**
- Use remap preview before apply.
- Confirm species/variation compatibility.
- Keep pre-edit backup so you can revert quickly.

## Prospect Editor: cannot open or save file

**Checks**
- Confirm you are using a decoded JSON prospect file.
- Ensure the file is not locked by another process.
- Try **Save As** to a new file path.

## Prospect Editor: update check not finding new build

**Checks**
- Confirm network access to GitHub releases.
- Verify update settings (prerelease toggle and interval).
- Confirm release tag naming follows `editor-v*`.
