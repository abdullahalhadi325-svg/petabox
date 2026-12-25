# PetaBox Roadmap

Status key: **Done** = finished, **In progress** = being built now,
**Planned** = designed, not started. No dates are promised; order is the
commitment, because each stage depends on the previous one being solid.

## Stage 0 — Design (Done)

- Product design and prototype screens for the drive experience.
- Architecture and data-model design: chunking, manifest, metadata
  index, security model (see [ARCHITECTURE.md](ARCHITECTURE.md)).

## Stage 1 — Core app (In progress)

- Android app shell with drive UI.
- Telegram login through the official on-device flow.
- File list from the metadata index; upload/download engine with
  per-chunk resume and checksum verification.
- Publish the app code in this repository after the first stable build.

## Stage 2 — Large files (Planned)

- Chunked upload for files above the platform per-file limit, with
  manifest-based, checksum-verified reassembly.
- Partial/corrupt state handling and orphan-chunk cleanup.
- Storage usage view that reports real account usage honestly.

## Stage 3 — Drive experience (Planned)

- Folders, rename/move (index-level), search, sort and filters.
- Image/video/document previews from upload-time thumbnails.
- Trash, restore and permanent delete with clear two-phase behaviour.

## Stage 4 — Sharing and vault (Planned)

- Share links with expiry and optional password, scoped to one file.
- Encrypted vault: client-side encryption with passphrase-derived keys
  and honest key-loss messaging.

## Stage 5 — Backup and versions (Planned)

- Scheduled backup of selected folders (photos/documents) respecting
  Wi-Fi-only settings, data caps and battery.
- File versioning with storage-cost controls.
- First public test build and feedback round.

## Non-goals

- No PetaBox server storing user files or credentials.
- No "unlimited forever" marketing; capacity follows the user's
  Telegram account and Telegram's terms.
- No features designed to evade platform limits or account restrictions.
