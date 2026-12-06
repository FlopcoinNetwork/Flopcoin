# Source audit of Flopcoin Core v2.0.0.0 → v2.0.1.0

Date: 2026-12-05 · Scope: the six repositories of the `FlopcoinNetwork` organisation · Method: reading the code,
`git diff` against upstream and against the previous release, text searches over the whole tree, and building and
verifying the signed release. This document lists what was checked, what was found and what was **not** checked.

## What was checked and the result

| Area | Result |
|---|---|
| Alert and update-notification keys (`alertPubKey`, `CAlert`) | None present. Nobody can push messages to nodes with a hidden key. |
| DNS seeds and fixed seeds | DNS seeds are project-run. Four fixed seeds: two project nodes and two third-party nodes (planned for removal). |
| Checkpoints | Existing checkpoints kept; one added (block 945500), verified against the live chain. |
| Hard-coded addresses and hosts in the sources | Only seed entries. No other hard-coded peers or servers. |
| External URLs | Project domains and well-known references only. No links to the former organisation or its channels. |
| Scripts, CI and `contrib/` | No download-and-execute patterns, no `eval` or encoded payloads, no network fetches outside dependency builds. |
| Names, e-mail addresses and handles of former maintainers | None remain in the sources. |
| Keys, passwords and tokens in the six repositories | None. Only placeholders such as `CHANGE_ME_*`. |
| Consensus files between v2.0.0.0 and v2.0.1.0 | Empty diff for `validation.cpp`, `pow.cpp`, `flopcoin.cpp`, `consensus/`, `amount.h`, `main.cpp`. |
| `chainparams.cpp` | Changed in 20 lines: checkpoint, seed host, sync-progress data, testnet and regtest separation. Mainnet genesis, fork heights, developer fee and message start unchanged. |
| Developer fee | Address and 10% rule are part of consensus for blocks 125000 to 600000. The chain is far past 600000, so it no longer applies. |

## Defects found and fixed (21 items)
Examples: a header file overwritten with zero bytes, build files silently excluded from the repository, a macOS
dependency option that broke the build, wrong ports and magic bytes in documentation and the p2p test framework,
missing licence texts and attribution for bundled fonts and upstream code, and unsafe placeholder passwords in the
explorer template. Each fix is a commit in this repository.

## Not checked (honest limitations)
- The contents of third-party source archives downloaded by `depends/` (only their hashes are pinned).
- Binary resources such as fonts and images beyond file-type validation.
- The 218 unit-test failures observed on the previous server build; they are not triaged yet.
- Behaviour of the installers and of the Linux and macOS binaries on clean machines.
- Compatibility of `wallet.dat` files from older versions (expected from the unchanged format, not tested here).

## Result
No backdoors, hidden update channels or data-exfiltration paths were found. The two third-party fixed seeds are
the only item we consider a real concern and are scheduled for removal. Questions or findings: team@flopcoin.net.
