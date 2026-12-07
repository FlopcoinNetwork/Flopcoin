# Roadmap

This roadmap lists planned work. It contains no dates, price targets or promises; items move when they are done.
Each item has a matching issue in this repository.

## Next release (v2.0.2.0)
- **Unify the wallet logo.** The main wallet window still shows the old logo (`src/qt/res/icons/wallet_bgcoin.png`,
  `share/pixmaps/`, installer images); the splash screen and window icon already use the new one.
- **Remove third-party fixed seeds** (`204.12.227.26`, `108.5.132.139`) from `src/chainparamsseeds.h` and rely on
  project-run seeds and DNS seeds.
- **Triage the `make check` failures.** Run the unit tests in CI, classify every failure (consensus, network,
  wallet, GUI, outdated test) and publish the result. Consensus-related findings are reviewed with extra care.
- **Update OpenSSL** (1.0.2u is no longer maintained) and **Qt**, keeping `wallet.dat` compatibility.
- ~~Fix the dead link to `FlopcoinNetwork/dips` in the sources~~ (done: now points to the Flopcoin issue tracker).

## Later
- Selected security fixes from upstream Dogecoin 1.14.x, Litecoin and Bitcoin, backported one at a time. Our tree is
  based on a very old branch, so wholesale merges are not an option.
- Reproducible builds (Gitian or Guix) and ARM64 binaries.
- Code signing for Windows and macOS.
- Version-based peer policy: only after exchanges and pool operators confirm the update, and as a separate release
  with a documented rollback.

## Principles
- No consensus change without a public issue, review and testnet run.
- Every release is built by public CI, signed, and published with honest known limitations.
- Reports of security problems go to team@flopcoin.net, not to public issues.
