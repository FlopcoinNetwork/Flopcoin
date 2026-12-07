# Flopcoin Core v2.0.1.1 Release Notes

Official contact: team@flopcoin.net · Hub: https://flopcoin.net

Release signing key: `Flopcoin Network Release Signing <team@flopcoin.net>`,
fingerprint `7CC271F51753FFA9DCA6FB7775C9E4D974FD659F` (`contrib/gpg/`).
Do not treat any binary as official unless its SHA256SUMS is signed with this key.

## Summary

A small interface release on top of v2.0.1.0. **No consensus changes, no network protocol changes**
(user agent stays `/Floptoshi:2.0.1/`, protocol version `70016`). Nodes running v2.0.1.0 and v2.0.0.0 keep
working with this version and no resync or wallet migration is needed.

## Changes

- **New Flopcoin logo** (neon palm at sunset) everywhere in the wallet: the Overview page of the Wallet window
  (`wallet_bgcoin.png`, which still showed the legacy logo in v2.0.1.0), application icons, Windows icon,
  installer banners (NSIS header and wizard images) and the paper wallet artwork.
- Removed links to resources that the project does not operate from documentation and source comments.
- The dead `dips` link in `paymentrequest.proto` now points to the Flopcoin issue tracker.
- New CI workflow that runs `make check` and keeps the full log, to classify the unit-test failures
  (work in progress for v2.0.2.0).

## How to verify

See the README and `contrib/gpg/README.md`: import the release key, check the fingerprint, run
`gpg --verify SHA256SUMS.asc SHA256SUMS`, then compare the SHA256 of your download.
