# Prospect Editor Advanced Guide

This page is for people doing bigger prospect edits and mount work.

## Read This First

- Make your own backup copy before every editing session.
- Recorder-level editing is powerful, but easiest way to break things.
- You are responsible for the edits you apply.
- Maintainers are not liable for save corruption, incompatibility, or data loss.

## Mount Species Swap and Talent Remap

Species swap has a preview so you can check talent remap changes before applying. The mount editor's **Overview** tab is where you pick a new species, preview the swap, and apply it. The **Talents** tab lists current talents and ranks so you can confirm what the remap will touch.

![Mount editor — Overview tab with species swap](images/editor/mountwizard.png)

![Mount editor — Talents tab](images/editor/mounttalent.png)

### Practical advice
- Always review preview output before clicking apply.
- Test one mount first before bulk editing.
- Keep a pre-swap backup.

### Heads-up
- Some swaps are lossy (talents dropped or rank-adjusted).
- Variation/species rules are enforced and out-of-range values may be corrected.

## Genetics and Safe Value Clamping

The editor clamps risky value ranges during apply/save and gives a radar view for genetics.

![Mount editor — Genetics tab with radar view](images/editor/mountradar.png)

### Practical advice
- Use this as a safety net, not permission to make extreme edits.
- Do small changes and verify in game.

## Recorder Inspector (Advanced Only)

Recorder Inspector gives low-level field access through quick-grid and wizard modes. You can open it from the main editor's **Characters** tab (to inspect per-character actor/component records) or from the mount editor's **Advanced** tab (to inspect raw mount recorder fields).

![Characters tab with Recorder Inspector open](images/editor/characters.png)

![Mount editor — Advanced tab with raw recorder fields](images/editor/mountraw.png)

### Practical advice
- Only touch fields you understand.
- Edit one field at a time, save, then test.

### Heads-up
- This is the riskiest editor area and can create game-incompatible saves.

## Unsaved Changes and Revert Flow

The editor tracks unsaved changes, highlights them, and supports revert paths.

### Practical advice
- Use visual highlights to verify exactly what changed.
- Revert before save if anything looks unexpected.

## Validation and Warning Prompts

Before saving, the editor checks key data and shows danger warnings for risky actions.

### Heads-up
- Passing validation is good, but it is not a guarantee that every advanced edit is safe in game.

## Decoded Export (`Raw` vs `Enriched`)

- `Raw`: fastest export.
- `Enriched`: extra metadata and summaries for deeper analysis.

Use export when troubleshooting or sharing debugging details. The **Diagnostics** tab lists all diagnostic-class components found in the prospect save and lets you inspect or remove selected entries — useful when a prospect fails to load in game and you need to narrow down the cause.

![Diagnostics tab](images/editor/diag.png)

## Updates and Theme

- Update checks and install handoff use `ManagerUpdater.exe`.
- Theme choice is saved and reused across sessions.

### Heads-up
- If updater is missing, install/update needs manual steps.
