# Comic 2.0 consolidation

Status: review branch, not approved for production migration. Baseline main `aec926a677a6d7f3f887d132faff555e617bcc00`; candidate PR #7 `1c96f461d7f9f9a1bd89b7825117511f59a66193`; overlapping PR #6 `9d403b70ea0598f8244ac601c2bcfe745c27f915`. Original branches remain intact.

## Technical baseline

Both candidate tips have successful CI: https://github.com/kaampi/Comic/actions/runs/45847862348 and https://github.com/kaampi/Comic/actions/runs/45967396727. PR #7 includes web and Windows Rust checks; this does not establish installed WebView or real browser migration compatibility. Do not merge both branches blindly. Compare PR #6 emergency-backup assertions and retain equivalent coverage.

## Release blockers to verify or resolve

- Migration reads the legacy collection and stages a fingerprint, but does not re-read the legacy source before publishing the new manifest. Verify an old application tab cannot silently diverge during or after migration. Provide explicit recovery/reconciliation rather than discarding either version.
- `decode` normalizes legacy data before migration comparison; verify against historical fixtures and raw source, including unknown or malformed fields, rather than treating normalized equality as proof of zero data loss.
- Validate actual historical format-1 backups, including malformed media; preserve original bytes and provide a recovery route when strict import rejects an old album.
- Test real IndexedDB with large albums, storage quota, interruption, concurrent tabs and restore on another installation. Verify emergency backups include unsaved edits and image-bearing pool state without writing storage.
- Unreachable revisions and blobs currently accumulate. Measure growth; do not introduce destructive garbage collection without a separate approved safety plan.
- Run all tests, typecheck and production build on the final candidate SHA; installed Windows smoke tests remain separate.

## Strategic scope

Local storage and recovery are Comic product work. Draft creativeAssetContract types are not approved RC2 contracts and should not become a dependency or release requirement. No new Codex client, grants, cloud AI or shared asset API is commissioned here. Existing local AI hardening must be reviewed separately from storage acceptance; preserve manual workflows. Do not merge main before migration and compatibility gates are satisfied.
