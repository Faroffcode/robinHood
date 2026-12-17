# Metrolist upstream synchronization

robinHood tracks https://github.com/MetrolistGroup/Metrolist as its upstream source.

## Automation

- `.github/workflows/upstream-sync.yml` checks upstream every day and can also be run manually from **Actions → Upstream Sync → Run workflow**.
- The workflow creates a dedicated branch and pull request; it never pushes directly to `main` or auto-merges.
- Merge conflicts stop the workflow. Resolve them manually before retrying.
- Review the app ID, app name, icons, package metadata, signing, release configuration, and robinHood-specific changes in every sync PR.

## Important migration note

This workflow automates Git-level upstream synchronization. It does not perform the initial Metrolist-to-robinHood source migration or automatically reapply branding changes. Complete that one-time migration first, then establish and test the customization layer. Until then, unrelated histories and overlapping files may produce conflicts, and the workflow is expected to stop safely rather than overwrite the current app.
