# Contributing to PetaBox

PetaBox is in active development; the app code will be published here
after the first stable build. Until then, the most useful contributions
are design feedback and real-world usage reports.

## Especially welcome

- **Usage reports:** if you already store files in Telegram (Saved
  Messages, a private channel), describe what breaks: finding files,
  size limits, sharing, organising. Concrete pain beats feature wishes.
- **Design review:** read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
  and challenge it — chunking, index sync, security model, platform
  limits.
- **Documentation fixes:** clarity, honesty of claims, missing limits.

## Ground rules

- Keep claims honest. PetaBox storage is the user's Telegram account
  under Telegram's limits and terms; contributions must not promise
  unlimited storage or limit evasion.
- No credentials, session data, or personal files in issues, pull
  requests or screenshots.
- Original work only; do not paste code or text from other projects
  without a compatible license and attribution.

## Once code is published

- Small, focused pull requests; describe device/Android version used for
  testing.
- Transfer-engine changes must include resume and checksum behaviour in
  their test notes — silent corruption is the failure mode we fear most.
- Security-sensitive changes (auth, vault, sharing) need an issue first
  so the design can be reviewed before code.

## License

By contributing, you agree that your contributions are licensed under the
project's [MIT License](LICENSE).
