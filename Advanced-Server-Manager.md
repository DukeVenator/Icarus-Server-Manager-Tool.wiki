# Server Manager Advanced Guide

This page is for hosts who want to tune things past the basic setup.

## Auto-Restart Rules (Set It Once)

You can combine restart rules for:

- crash recovery
- interval restart
- empty-server restart
- high-memory restart

### Practical advice
- Start with conservative values.
- Let it run a day or two.
- Tighten thresholds after you see normal behavior.

### Heads-up
- Empty-server detection comes from log hints, so it is "best effort."
- If you pause interval restarts while empty, countdown behavior can look different than expected.

## Graceful Shutdown vs Force Kill

Normal stop/restart tries graceful shutdown first, then escalates if needed.

### Practical advice
- Use normal stop for regular maintenance.
- Save force kill for genuine stuck/hung cases.
- If shutdown times out often, increase graceful timeout.

## Scheduled Restart Window

If you want predictable maintenance, set a daily update window and let the manager restart during quiet hours.

### Heads-up
- If the app is not running during the trigger minute, it will try again next day.

## Discord Webhooks Without Spam

Webhook supports per-event toggles (start/stop/crash/warnings/player hints/heartbeat).

### Practical advice
- Start with only start/stop/crash.
- Add chat/gameplay events later if your community wants more detail.
- Use throttles if channel noise gets high.

## Console Filters (Make Logs Usable)

Presets:

- `Minimal`
- `Balanced`
- `Verbose`
- `QuietGame`
- `Custom`

Use filters for readability; raw logs are still written to disk.

## Stats Tab (When Something Feels Off)

Use stats to spot:

- memory growth over time
- CPU spikes
- unexpected restart patterns
- player activity hints

You can export CSV for deeper troubleshooting.

## Backups, Presets, and Migration

- Save presets for repeatable server configurations.
- Export/import full config bundles when moving hosts.
- Back up INI and world/prospect files before major changes.

## App Updates

Server Manager can check releases and hand off replacement to `ManagerUpdater.exe`.

### Heads-up
- The updater exe must exist next to the app.
- Release tags and artifact names should stay consistent.
