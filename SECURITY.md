# Security

## Security model

Nana Terminal Intelligence is a private terminal. Its security model is:

- **Authentication first.** The public front-end shell contains no data.
  Every data route requires a valid, server-issued session.
- **Server-side sessions.** Sessions are issued and revoked by the state
  service, expire automatically, and can be revoked per session or across
  all other sessions from the account page.
- **Rate-limited sign-in.** Repeated failed sign-in attempts trigger a
  temporary block. Authentication events, successful and failed, are
  recorded with timestamp, network address and client details.
- **Per-account isolation.** Plans and settings are scoped to the account
  that owns them. Account administration is restricted to the owner
  account, which cannot be deleted, disabled or demoted.
- **Password storage.** Passwords are stored only as salted, iterated
  hashes (PBKDF2). Plaintext passwords are never stored or logged.
- **Transport and framing.** The terminal is served over HTTPS only, with
  HSTS, a content security policy that forbids framing, and frame denial
  headers.
- **No secrets in this repository.** This repository contains product
  documentation and a sample-data demo. It contains no credentials, no
  service endpoints of the production system, and no live data.

## Reporting a vulnerability

If you believe you have found a security issue in the public demo or in
this documentation, please open an issue in this repository describing the
problem and the steps to reproduce it. Do not include credentials or
personal data in the report.
