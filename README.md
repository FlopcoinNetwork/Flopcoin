# Flopcoin

[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](COPYING)
[![Version](https://img.shields.io/badge/version-2.0.1.0-blue.svg)](https://github.com/FlopcoinNetwork/Flopcoin/releases)

**Flopcoin** — a community-owned, Scrypt-mined cryptocurrency with AuxPoW (merge-mining)
support, maintaining full consensus compatibility with the legacy Flopcoin chain from
block 0 (genesis `05/12/2024 - This is Flopcoin.`).

This repository contains the official reference implementation of the Flopcoin Core
client (`flopcoind`, `flopcoin-cli`, `flopcoin-tx`, `flopcoin-qt`).

---

## Key facts

| Item | Value |
|---|---|
| Client version | **v2.0.1.0** (user agent `/Floptoshi:2.0.1.0/`, protocol `70016`) |
| PoW algorithm | Scrypt |
| Merge-mining | AuxPoW active from block `110000` |
| Block time | 60 seconds (DigiShield retargeting post-block `145`) |
| P2P port | `32552` (mainnet) / `42552` (testnet) / `18444` (regtest) |
| RPC port | `32551` (mainnet, bound to `127.0.0.1`) / `42551` (testnet) / `18332` (regtest) |
| Network magic | `fa bf b5 da` (mainnet) / `fa bf b5 db` (testnet) / `fa bf b5 dc` (regtest) |
| Last checkpoint | `945500` → `ea7a6176e0b7bc99cb6384ac1b482ea9f30d08e0ba06cf17583300c630cb49b3` |
| Consensus hardfork | v2.0 at block `125000` |
| Developer fee | 10% of block reward, enforced by consensus between blocks `125000` and `600000` |
| Lineage | Fork of Dogecoin Core 1.14.9 (itself derived from Bitcoin Core / Litecoin); MIT |

> **Note for exchanges and pools:** the developer-fee period is a *consensus rule*
> during blocks `125000–600000`. See [docs/EXCHANGE_INTEGRATION.md](docs/EXCHANGE_INTEGRATION.md)
> and [docs/POOL_SETUP.md](docs/POOL_SETUP.md) for exact payload rules.

---

## Links

- Website: <https://flopcoin.net>
- Block explorer: <https://explorer.flopcoin.net>
- Light wallets (ElectrumX): `electrumx1.flopcoin.net`, `electrumx2.flopcoin.net`
- Seeds: `seed.flopcoin.net`, `seed2.flopcoin.net` (nodes `node1.flopcoin.net`, `node2.flopcoin.net`)
- Releases: <https://github.com/FlopcoinNetwork/Flopcoin/releases>
- Security contact: [SECURITY.md](SECURITY.md)

---

## Build

See [doc/build-unix.md](doc/build-unix.md), [doc/build-windows.md](doc/build-windows.md) and
[doc/build-macos.md](doc/build-macos.md) for the full instructions. A quick start on Linux:

```sh
./autogen.sh
./configure          # add --with-gui=qt5 --enable-wallet as needed
make -j"$(nproc)"
```

To build with the pinned dependency set:

```sh
cd depends
make                    # cross-compilation toolchain
cd ..
./autogen.sh
./configure --prefix=$(pwd)/depends/x86_64-pc-linux-gnu
make -j"$(nproc)"
```

Binaries are produced in `src/` (`flopcoind`, `flopcoin-cli`, `flopcoin-tx`) and `src/qt/`
(`flopcoin-qt`).

---

## Running

```sh
# headless daemon
./src/flopcoind -daemon
# CLI
./src/flopcoin-cli getblockchaininfo
# GUI
./src/qt/flopcoin-qt
```

Default data directory: `~/.flopcoin/` (Linux/macOS) or `%APPDATA%\Flopcoin\` (Windows).
A minimal reference configuration is provided in [docs/flopcoin.conf](docs/flopcoin.conf).

---

## Ecosystem

| Repository | Purpose |
|---|---|
| [`FlopcoinNetwork/Flopcoin`](https://github.com/FlopcoinNetwork/Flopcoin) | This repository (Core daemon, RPC, wallet, GUI) |
| [`FlopcoinNetwork/FlopBlocks`](https://github.com/FlopcoinNetwork/FlopBlocks) | Block explorer (fork of eIquidus / Iquidus Explorer) |
| [`FlopcoinNetwork/Electrumx-Flop`](https://github.com/FlopcoinNetwork/Electrumx-Flop) | ElectrumX server for light wallets |
| [`FlopcoinNetwork/flopcoin-seeder`](https://github.com/FlopcoinNetwork/flopcoin-seeder) | DNS seed crawler |
| [`FlopcoinNetwork/WFLOP-Contract`](https://github.com/FlopcoinNetwork/WFLOP-Contract) | Wrapped Flopcoin (ERC-20 on Polygon) |

---

## Project documents

- [Changelog](CHANGELOG.md): what changed in each release
- [Source audit](docs/AUDIT.md): what was checked, found and not checked
- [Roadmap](ROADMAP.md): planned work (every item has an issue)
- [Security policy](SECURITY.md): report vulnerabilities privately

If the project is useful to you, a star on GitHub helps others find the official repository.

## Contributing

We welcome contributions. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, follow the
existing coding conventions (C++11, consistent with upstream Bitcoin/Dogecoin Core style),
and open a pull request. Release binaries are built by GitHub Actions
(`.github/workflows/release.yml`) and their `SHA256SUMS` is signed with the release key in
`contrib/gpg/` (fingerprint `7CC271F51753FFA9DCA6FB7775C9E4D974FD659F`). Deterministic
Gitian/Guix builds are planned for v2.0.2 (`contrib/gitian-build.sh` is kept for reference).

## Security

Found a vulnerability? **Do not open a public issue.** Report privately to
`team@flopcoin.net` per [SECURITY.md](SECURITY.md). Security-relevant fixes receive
coordinated disclosure.

## License

Flopcoin Core is released under the terms of the MIT license. See [COPYING](COPYING)
for more information or see <https://opensource.org/licenses/MIT>.