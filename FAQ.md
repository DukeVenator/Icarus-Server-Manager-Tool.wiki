# FAQ

## Is this official?
No. This is a community tool built to simplify Icarus dedicated server management on Windows.

## Does this replace the game server?
No. It manages and launches the official dedicated server.

## Where are manager settings stored?
`%LocalAppData%\IcarusServerManager\manager-options.json`

## Where are logs stored?
Manager logs are written next to the executable in `logs/`.

## Do console filters delete logs?
No. They only change what is shown in the app console UI.

## Which settings go to INI vs manager options?
- **Save to INI**: game server settings
- **Save Manager Options**: app behavior (theme, automation, webhook, logging view)

## What does Force Kill do?
It immediately terminates the process tree and may skip graceful save/flush.

## Does dark mode stay enabled?
Yes. Theme is persisted in manager options and dark is the default for new installs.

## Can I migrate to another machine?
Yes. Use export/import config bundles and copy server/prospect data as needed.
