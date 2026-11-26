# Flopcoin Core v2.0.1.0 Release Notes

Date: 2026-11-27

Official contact: team@flopcoin.net · Hub: https://flopcoin.net

**Verification status (read this first).** Source changes in this release were prepared and
reviewed by reading the code; they have **not yet been compiled or tested**. The first
compile, the `make check` triage and the signed binaries come from the GitHub Actions workflow
after the repository is published. Do not treat any binary as official unless its SHA256SUMS
is signed with the release key below.

Release signing key: `Flopcoin Network Release Signing <team@flopcoin.net>`,
fingerprint `7CC271F51753FFA9DCA6FB7775C9E4D974FD659F` (`contrib/gpg/`).

## Summary

This is the first release prepared by the **Flopcoin Network** team following a
full security audit of the codebase and a migration to a new official GitHub
organisation (`FlopcoinNetwork`).

## Highlights

- **Security audit**: complete source audit of v2.0.0.0 against the upstream
  Dogecoin v1.14.9 baseline (byte-level diff) and compiled-binary strings review.
  No backdoors or hidden exfiltration paths were found.
- **Rebranded repository links**: all references to the previous `Flopcoin`
  GitHub organisation and old developer infrastructure were replaced with
  `FlopcoinNetwork` and `flopcoin.net`.

## Changes since v2.0.0.0

- Client version bumped to **2.0.1.0** (user agent `/Floptoshi:2.0.1.0/`,
  protocol version `70016`).
- Checkpoint at height **945500**
  (`ea7a6176e0b7bc99cb6384ac1b482ea9f30d08e0ba06cf17583300c630cb49b3`), confirmed on both
  project nodes (244 confirmations when checked on 2026-11-26).
- DNS seeds: `seed.flopcoin.net` and `seed2.flopcoin.net`, now served by project-run seeders.
- Four fixed seed IPs added to `chainparamsseeds.h` (only addresses reachable on tcp/32552
  when checked): `193.149.180.166`, `199.91.221.104`, `204.12.227.26`, `108.5.132.139`.
- `chainTxData` refreshed to block 945767 (1,145,686 transactions); affects only the
  sync-progress estimate.
- **Testnet and regtest separated from mainnet** (no effect on mainnet): testnet uses magic
  `fa bf b5 db`, P2P port 42552, RPC port 42551 and no third-party DNS seeds; regtest uses
  magic `fa bf b5 dc`. Testnet users must start over on the new testnet.
- **New design system "Palm Protocol"**: new logo and icons (`flopcoin.png`, `.ico`, `.icns`),
  dark splash screen, bundled fonts Inter and JetBrains Mono (SIL OFL 1.1). Comic Neue,
  Comic Sans and Infoma were removed. See `.github/BRAND_IDENTITY.md`.
- `depends/`: miniupnpc updated to 2.1.20190625 (sha256 in `depends/packages/miniupnpc.mk`).
  OpenSSL stays at 1.0.2u in this release; see "Known limitations".
- Organisation domain in the Qt app is now `flopcoin.net`; copyright year 2026.
- Release-signing key published in `contrib/gpg/` and `contrib/gitian-keys/`.
- New documentation: `docs/EXCHANGE_INTEGRATION.md`, `docs/POOL_SETUP.md`,
  reference `docs/flopcoin.conf`.
- Release automation: `.github/workflows/release.yml` builds Linux, Windows and macOS x86_64
  from the pinned `depends/` set (ubuntu:20.04 container, cross-compiled Windows/macOS), publishes
  `SHA256SUMS` signed with the release key (`SHA256SUMS.asc`) and creates a draft GitHub Release.
  Builds are not yet bit-for-bit reproducible.

## Consensus

**No consensus changes.** Genesis, fork heights (V3 `111000`, AuxPoW `110000`,
v2.0 `125000`), the developer-fee window (`125000–600000`, 10% of subsidy) and
the mainnet message-start bytes (`fa bf b5 da`) are unchanged. Mainnet block and transaction
validation code is not modified, so the release is intended to be chain-compatible with
v2.0.0.0 nodes and with existing `wallet.dat` files (Berkeley DB 5.3 format unchanged).
This has not been verified by a build yet (see the verification status above).

## Resolved / known items

- The `make check` suite reported 218 failures on the previous server build (commit
  `3ad241b`). They have not been triaged yet; the triage will be published with the first
  CI run.
- GUI builds for Linux/Windows/macOS are produced by the new CI workflow; the checksum
  manifest is GPG-signed. Authenticode / Apple code signing is planned for subsequent releases.
- Users of light wallets (ElectrumX) do not need to upgrade; address format is
  unchanged.

## Known limitations

- **OpenSSL 1.0.2u remains in `depends/`.** OpenSSL 1.1.1w is not a drop-in replacement: the
  Qt 5.7.1 build in `depends/` does not support OpenSSL 1.1, `src/util.cpp` still uses the
  1.0 locking callbacks and the recipe is 1.0.2-specific. The upgrade is planned for v2.0.2
  together with Qt 5.15 (reference hash of 1.1.1w is in `contrib/gpg/SHA256SUMS-depends`).
- The CI workflow uses `depends/` (OpenSSL 1.0.2u, Qt 5.7.1, Boost 1.63, Berkeley DB 5.3.28),
  so release binaries match the dependency set documented here. The macOS build targets
  macOS 10.8+ on x86_64 and is not notarised/code-signed by Apple; verify it with `SHA256SUMS.asc`.
  Reproducible Gitian/Guix builds and ARM64 are planned for v2.0.2.
- The Qt visuals (splash, fonts, icons) have not been looked at in a running wallet yet.
- `doc/man/*.1` still describe the previous build and will be regenerated from CI binaries.
- Fixed seeds: only four nodes are listed; the list will grow with the next release.

## Acknowledgements

This release is dedicated to the Flopcoin community. Special thanks to all node
operators, exchanges, mining partners (Mining-Dutch, Blazecoin and others),
and the light-wallet users that keep the network healthy.