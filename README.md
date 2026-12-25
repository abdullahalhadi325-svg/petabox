# PetaBox

A personal cloud drive app for Android, backed by your own Telegram
account.

> **Status: in active development.** This repository currently holds the
> product design and architecture documentation. The app code will be
> published here after the first stable build. Nothing here is a
> downloadable release yet.

## The problem

Phone storage fills up fast — videos, photos, documents, course files —
while cloud storage subscriptions are priced for other markets and need
a payment card many people in Bangladesh do not have. At the same time,
people already keep a Telegram account with generous file storage sitting
unused, and they already send themselves files through Saved Messages as
a makeshift drive. It works, until they need folders, search, a file
larger than the per-file limit, or any idea of what they stored where.

PetaBox turns that habit into a real drive interface, without renting
servers or holding your files on someone else's backend.

## How it works (planned architecture)

- You sign in with **your own Telegram account**, through Telegram's own
  login flow, on your device.
- Files are stored in a private space in your account. Large files are
  split into chunks under the platform's per-file limit and reassembled
  on download, with checksums verifying every part.
- A metadata index — folders, names, search, trash, versions — is
  maintained by the app and backed up into your account, so a new phone
  can rebuild your drive view.
- Uploads and downloads resume after interruptions instead of starting
  over.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design and
[docs/ROADMAP.md](docs/ROADMAP.md) for the build order.

## Features

| Area | Status |
| --- | --- |
| Product design and prototype screens | Done |
| Architecture and data-model design | Done |
| Android app build | In progress |
| Telegram login (on-device, official flow) | In progress |
| Upload/download engine with resume | In progress |
| Chunked large files (split + verified reassembly) | Planned |
| Folders, search, previews from a local index | Planned |
| Share links with expiry and optional password | Planned |
| Encrypted vault for sensitive files | Planned |
| Automatic backup scheduling (photos/documents) | Planned |
| Trash, restore and file versioning | Planned |

## Honest limits

PetaBox is a client for storage you already have; it is not magic.

- Your files live in **your Telegram account**, under Telegram's limits
  and terms of service. If Telegram changes those limits, PetaBox
  inherits the change. There is no honest "unlimited forever" promise,
  so we do not make one.
- Account safety matters: the app is designed to operate within
  Telegram's rules and rate limits, at normal human usage rates.
- PetaBox never asks for your login code on a server. Authentication
  happens on your device through Telegram's own flow, and session data
  stays on the device.
- Keep another copy of anything truly irreplaceable. A drive backed by
  one account is convenient, not a backup strategy by itself.

## Roadmap

1. Core Android app: login, file list, upload/download with resume.
2. Chunked large-file support with checksum-verified reassembly.
3. Folders, search, previews, trash and restore.
4. Share links with expiry/password; encrypted vault.
5. Scheduled backups and versioning; first public test build.

Details and reasoning: [docs/ROADMAP.md](docs/ROADMAP.md).

## Contributing

Design feedback and issue reports are welcome while the app is being
built — especially from people who already use Telegram as storage and
can describe where it breaks for them. See
[CONTRIBUTING.md](CONTRIBUTING.md). Security reports:
[SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Abdullah Al Hadi
