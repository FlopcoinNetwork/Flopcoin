# Changelog

All notable changes to Flopcoin Core are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/). Consensus rules are listed separately in every release.

### Unreleased (v2.0.2.0 development)
- docs: exchange integration guide and pool setup guide now reference v2.0.1.1.

## [2.0.1.1] - 2026-12-07

Interface release. No consensus or network protocol changes; v2.0.1.0 and v2.0.0.0 nodes keep working.
Release notes: `doc/release-notes/release-notes-2.0.1.1.md`.

### Changed
- New Flopcoin logo (neon palm at sunset) in the app icons, installer banners, Windows icon and the wallet
  Overview page (`wallet_bgcoin.png`), the paper wallet artwork and the developer documentation.
  The v2.0.1.0 download still shows the legacy logo in the Overview page; the next release fixes it.
- Removed links to resources that the project does not operate (forum threads, old chat and Reddit links) from
  the documentation, source comments and release-note files. The dead `dips` link now points to the issue tracker.

### CI
- New workflow `tests.yml` runs `make check` on every push to `dev/**` and uploads the full log, so that every
  failing unit test can be classified instead of being hidden. Tests are not disabled and consensus code is not touched.

## [2.0.1.0] - 2026-12-05

First release prepared by the Flopcoin Network team after a source audit of v2.0.0.0
(`3ad241b`). Binaries are built in public by GitHub Actions and `SHA256SUMS` is signed with the release key
`7CC2 71F5 1753 FFA9 DCA6 FB77 75C9 E4D9 74FD 659F`.

### Consensus
- **No consensus changes.** Genesis, fork heights (AuxPoW 110000, V3 111000, v2.0 125000), the
  developer-fee window (blocks 125000 to 600000) and the mainnet message start `fa bf b5 da` are unchanged.
  Consensus files (`validation.cpp`, `pow.cpp`, `flopcoin.cpp`, `consensus/`) have an empty diff against v2.0.0.0.

### Added
- Checkpoint at block 945500 and refreshed `chainTxData` (block 945767).
- Project-run DNS seeds `seed.flopcoin.net` and `seed2.flopcoin.net`; four fixed seeds.
- Signed releases for Linux, Windows and macOS (x86_64) with a public build workflow.
- Release signing key and verification instructions (`contrib/gpg/`).
- Exchange and pool integration guides (`docs/EXCHANGE_INTEGRATION.md`, `docs/POOL_SETUP.md`) and a reference `flopcoin.conf`.
- New design system (logo, dark splash screen, Inter and JetBrains Mono fonts, SIL OFL licences included).

### Changed
- Testnet and regtest now have their own message start bytes and ports (testnet `fa bf b5 db`, port 42552;
  regtest `fa bf b5 dc`) and no third-party DNS seeds. Mainnet is unaffected.
- All references to the previous GitHub organisation and old developer infrastructure were replaced with
  `FlopcoinNetwork` and `flopcoin.net`.
- `miniupnpc` updated to 2.1.20190625 in `depends/`.

### Fixed
- Restored `src/zmq/zmqpublishnotifier.h`, which had been replaced by 1367 zero bytes (build with ZMQ failed).
- Restored build files that were dropped from the index by `.gitignore` rules (`depends/Makefile`, `univalue` generator and m4 files).
- macOS dependency build (`miniupnpc` option that broke the static library step).
- Documentation errors: wrong testnet ports, broken links, a control character in `contrib/gitian-keys/README.md`.
- `qa/rpc-tests` p2p magic bytes now match `chainparams.cpp`.
- Release workflow: staging of release files no longer collides with `make deploy` output.

### Security and licensing
- Source audit: no backdoors, hidden update channels or exfiltration paths were found. Details: [`docs/AUDIT.md`](docs/AUDIT.md).
- Added the missing licence text and attribution for the bundled Noto Sans font.
- Explorer, ElectrumX, seeder and wrapped-token repositories received correct upstream attribution and licences.

### Known limitations
- The automated test suite (`make check`) is not part of the release build and had 218 failures on the previous
  server build; they are not triaged yet ([roadmap](ROADMAP.md)).
- OpenSSL 1.0.2u, Qt 5.7.1, Boost 1.63 and Berkeley DB 5.3.28 remain in `depends/`.
- Windows and macOS builds are not code-signed or notarized; verify them with `SHA256SUMS.asc`.
- Two of the four fixed seed addresses belong to third parties and are planned for removal.
- Builds are not yet bit-for-bit reproducible.

## [2.0.0.0] - 2025-04-01

Previous release by the former maintainers. See the release notes in `doc/release-notes/`.
