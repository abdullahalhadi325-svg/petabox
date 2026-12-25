# PetaBox Architecture (design)

This document describes the planned design. Parts marked **planned** are
not built yet; the app is in active development and code will be
published after the first stable build.

## Overview

PetaBox is an Android client. There is no PetaBox server holding user
files. Storage is the user's own Telegram account; the app provides the
drive experience — folders, search, previews, sharing controls — on top
of message-based blob storage.

```text
Android app
├── UI (drive, folders, search, previews, settings)
├── Metadata index (local database + synced index file)
├── Transfer engine (chunking, resume, checksums, rate limiting)
├── Telegram client layer (official login flow, message/file APIs)
└── Local cache (thumbnails, recent files, upload queue)
        │
        ▼
User's own Telegram account (private storage space)
```

## Storage model

Telegram messages are immutable blobs; there are no folders or renames.
PetaBox therefore splits responsibility:

- **Blobs** live as file messages in a private space in the user's
  account.
- **Meaning** — names, folders, tags, trash state, versions, share
  settings — lives in the metadata index owned by the app.

### Chunking (planned)

Files above a safe chunk size (comfortably under the platform per-file
limit for the account type) are split into numbered parts. Each file has
a manifest recording original name, size, MIME type, chunk count,
per-chunk message IDs, per-chunk checksums and a whole-file checksum.
Downloads reassemble parts in order and verify checksums before
presenting the file as complete. Part naming includes the file ID and
index so manual recovery remains possible outside the app.

### Metadata index

- Local database drives listing, folders and search, fully offline.
- A compact, format-versioned index file is stored in the account so a
  new device can rebuild the drive.
- Deletes are two-phase: trash in the index first, blob deletion later
  or never, per user setting. Restore must always be possible until the
  user empties trash.

## Transfer engine (in progress)

- Upload/download progress persisted per chunk; killing the app or
  losing network resumes instead of restarting.
- Modest parallelism with backoff on rate-limit responses. The app
  stays well inside platform limits — account safety over speed.
- Partial states are explicit: uploading, partial, complete, corrupted.
  A file is never shown as safely stored until its manifest and
  checksums verify.
- Thumbnails/previews generated at upload time and stored as small
  separate blobs, so grids never fetch full files.

## Security model

- **Authentication:** Telegram's own login flow on the user's device.
  Login codes are never sent to any PetaBox server — there is no server
  in the loop. Session material stays on-device, encrypted at rest.
- **Default storage:** files stored as-is in the user's account. Anyone
  with access to that Telegram account can see them; the UI will say so
  plainly.
- **Vault (planned):** client-side encryption before upload for files
  the user marks sensitive, with keys derived from a user passphrase.
  Lost passphrase means lost vault files — designed and messaged
  honestly, with no recovery backdoor.
- **Share links (planned):** expiry and optional password, scoped to a
  single file, never exposing account identity or other files.

## Platform respect

PetaBox is designed to operate within Telegram's terms and documented
API limits: official client libraries, human-plausible request rates,
backoff on flood-wait responses, and no features aimed at evading
limits, bans or paid tiers. Storage capacity is whatever the user's
account provides under current Telegram policy; the app states this
instead of promising unlimited storage.

## Open design questions

- Index sync conflict handling when two devices edit folders offline.
- Versioning storage cost versus usefulness for large media files.
- Backup scheduling that respects battery, data caps and metered
  connections common in Bangladesh.
