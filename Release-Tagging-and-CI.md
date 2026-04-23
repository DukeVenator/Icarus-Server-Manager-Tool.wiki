# Release Tagging and CI

Use this page when you are publishing a release for either app in this repo.

## Tag Naming Rules

- Server Manager preferred tags: `manager-v*` (example: `manager-v1.0.9`)
- Server Manager legacy tags: `v*` (still supported)
- Prospect Editor tags: `editor-v*` (example: `editor-v1.0.1`)

## What Runs on Each Trigger

- `dotnet-ci.yml`
  - Runs build + test on branch and pull request updates.
  - Ignores release tags to avoid duplicate CI on tag pushes.
- `release-manager.yml`
  - Triggered by `manager-v*` (and legacy `v*`) tags.
  - Publishes `IcarusServerManager-<tag>-win-x64.zip`.
  - Updates the README manager release block.
- `release-editor.yml`
  - Triggered by `editor-v*` tags.
  - Publishes `IcarusProspectEditor-<tag>-win-x64.zip`.
  - Updates the README editor release block.

## Typical Release Commands

```bash
# Server Manager preferred track
git tag manager-v1.0.9
git push origin manager-v1.0.9

# Server Manager legacy track
git tag v1.0.8
git push origin v1.0.8

# Prospect Editor track
git tag editor-v1.0.1
git push origin editor-v1.0.1
```

## Workflow Notes

- Keep release tags clean and consistent with semantic versioning.
- If both apps release near the same time, tag them separately so assets stay clear.
- Both apps rely on `ManagerUpdater.exe` for in-place executable replacement.

## Quick Troubleshooting

- Tag pushed but no release:
  - Confirm tag matches workflow pattern exactly.
  - Check Actions tab for failed workflow runs.
- Wrong artifact name:
  - Verify publish output naming in release workflow.
- README release block not updated:
  - Confirm workflow has permission to commit release block changes.
