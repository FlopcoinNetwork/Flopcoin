# Security Policy

## Supported versions

This repository implements the Flopcoin Core client. Security updates are provided
for the latest stable release only.

| Version | Supported |
|---|---|
| v2.0.1.x | ✅ |
| v2.0.0.x | ⚠️ maintenance only |
| older   | ❌ |

## Reporting a Vulnerability

**Please do not open a public issue for security problems.**

Report vulnerabilities privately to the Flopcoin Network security team:

- E-mail: **team@flopcoin.net**
- Subject prefix: `[SECURITY]`

You may optionally include a PGP-encrypted payload. The official release-signing key
is published at <https://flopcoin.net> and in `contrib/gpg/` of this repository
(fingerprint `7CC271F51753FFA9DCA6FB7775C9E4D974FD659F`).

### What to include

- Affected component (e.g. `src/wallet/*`, RPC, P2P, build toolchain).
- Minimal reproduction steps or proof-of-concept (never include live private keys).
- Impact assessment (remote/local, confidentiality/integrity/availability).

## Process

1. Acknowledgment of the report within **3 business days**.
2. Assessment and fix within a reasonable period; coordinated disclosure.
3. You will be credited (unless anonymity is requested).

## Scope

- Flopcoin Core source in this repository.
- Configuration and build tooling shipped with the source.

Out of scope: the block explorer, ElectrumX, DNS seeder and smart-contract
repositories — those live in their own repos under this organisation and follow the
same reporting policy via `team@flopcoin.net`.
