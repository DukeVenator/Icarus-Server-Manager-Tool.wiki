# FAQ

## Is this official?
No. This is a community tool built to simplify Icarus dedicated server management on Windows.

## Which app should I use?
- Use **Server Manager** to run and maintain a dedicated server.
- Use **Prospect Editor** to edit decoded prospect JSON.

## Does Server Manager replace the game server?
No. It manages and launches the official dedicated server.

## Where are Server Manager settings stored?
`%LocalAppData%\IcarusServerManager\manager-options.json`

## Where are logs stored?
- Server Manager logs: `logs/` next to the executable.
- Prospect Editor logs: `%LocalAppData%\IcarusProspectEditor\logs\`.

## Do console filters delete logs?
No. They only change what is shown in Server Manager's app console UI.

## Which settings go to INI vs manager options?
- **Save to INI**: game server settings
- **Save Manager Options**: app behavior (theme, automation, webhook, logging view)

## What does Force Kill do?
It immediately terminates the process tree and may skip graceful save/flush.

## Does dark mode stay enabled?
Yes. Theme is persisted in manager options and dark is the default for new installs.

## Can I migrate Server Manager to another machine?
Yes. Use export/import config bundles and copy server/prospect data as needed.

## Is Prospect Editor safe to use?
It includes validation, prompts, and backup-on-save for existing files, but advanced edits can still break saves.

## Who is responsible if a save gets corrupted after editing?
You are responsible for your edits. Always keep external backups before editing. Maintainers are not liable for data loss or corrupted/incompatible saves.
