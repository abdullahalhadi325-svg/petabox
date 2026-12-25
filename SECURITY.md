# Security Policy

PetaBox handles access to a user's Telegram account and their files, so
security reports are welcome even while the app is in development.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Email
**contact@futurebuildersvs.indevs.in** with a description, reproduction
steps if applicable, and the impact you believe it has. You should
receive an acknowledgement within a few days; please allow a reasonable
fix window before public disclosure.

## Design commitments to test against

- Authentication happens through Telegram's own login flow on the
  user's device. PetaBox has no server collecting login codes or
  session material; any design or code path suggesting otherwise is a
  bug.
- Session data stays on-device, encrypted at rest.
- Share links (planned) are scoped to a single file, expire, and can be
  password-protected; they must never expose account identity or other
  files.
- The vault (planned) encrypts client-side with passphrase-derived keys
  and has no recovery backdoor; key loss means vault loss, stated
  plainly to users.

## Out of scope

- Telegram platform vulnerabilities (report those to Telegram).
- Consequences of a user sharing their own account credentials or login
  codes with third parties.
- Storage limit changes made by Telegram; PetaBox inherits platform
  limits and says so.
