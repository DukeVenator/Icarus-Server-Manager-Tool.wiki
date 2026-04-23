# Prospect Editor Quick Start

Use this page for first-time setup and safe editing.

## Requirements

- Windows machine
- `.NET 8 Desktop Runtime`
- A decoded prospect JSON you want to edit

## 10-Minute First Setup

1. Download the latest editor release zip from GitHub releases.
2. Extract and run `IcarusProspectEditor.exe`.
3. Click **Open Prospect** and pick your decoded JSON.
4. Review values in **Metadata**, **Members**, and **Mounts**.
5. Apply only the changes you understand.
6. Click **Save**.

## What You Will See

### Metadata tab

Core prospect fields (lobby name, prospect ID, difficulty, drop point, claimed account, prospect state, elapsed time, cost/reward, insurance, no-respawns).

![Metadata tab](images/editor/metadata.png)

### Members tab

Grid of associated members (account, character, user ID, slot, experience, status, settled, currently playing).

![Members tab](images/editor/players.png)

### Mounts tab (dedicated editor)

Mounts open in a dedicated editor window with Overview, Genetics, Talents, and Advanced tabs. See the [Prospect Editor Advanced Deep Dive](Advanced-Prospect-Editor) for details.

## Safety Rules Before You Edit

- Make an external backup copy before editing any prospect/save file.
- Treat recorder-level edits as advanced/high-risk.
- Validate changes in game after save.
- Maintainers are not liable for data loss or save corruption from edits.

## Useful Toolbar Actions

- **Save As** for a separate edited copy.
- **Export Decoded** for raw/enriched diagnostic output.
- **Check for updates** to get new editor fixes/features.
- **Log folder** for troubleshooting.

## First Session Checklist

- Confirm your edited prospect loads in game.
- Keep the original backup until you have played successfully.
- If uncertain, revert and retry with smaller edits.
