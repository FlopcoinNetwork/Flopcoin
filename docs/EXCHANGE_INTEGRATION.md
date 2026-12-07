# Exchange Integration Guide — Flopcoin

This guide is written for exchanges, custodians and backend integrators that need to
connect to the Flopcoin network in a safe, compatible way.

> Last updated: 2026-12-07 · Applies to **Flopcoin Core v2.0.1.1** (protocol 70016).
> Reference chain data: height ≈ 945,500 · checkpoint `ea7a6176e0b7bc99cb6384ac1b482ea9f30d08e0ba06cf17583300c630cb49b3`.

## 1. Network parameters (mainnet)

| Parameter | Value |
|---|---|
| P2P port | `32552` |
| RPC port | `32551` |
| Message start | `fa bf b5 da` |
| Protocol version | `70016` |
| Min peer protocol | `70016` (v2.0.0.0+ clients only) |
| Address prefix (P2PKH) | `0x23` → addresses start with **`F`** |
| Address prefix (P2SH) | `0x16` |
| WIF prefix | `0x9e` |
| Block time / retarget | 60 s / DigiShield |
| Coinbase maturity | 30 blocks |
| Developer fee (consensus) | **10%** of block subsidy, blocks **125000–600000** |

## 2. Running a full node

Build from source (see repository README) or use a signed release binary.

```sh
./src/flopcoind -daemon -server=1 \
  -rpcuser=flopcoinrpc \
  -rpcpassword=<long-random-password> \
  -rpcallowip=<your-backend-ip> \
  -txindex=1 \
  -dbcache=2048
```

Prefer **RPC cookie authentication** (`~/.flopcoin/.cookie`) for local tooling and
`rpcallowip` + `rpcuser`/`rpcpassword` only for internal network access. Never expose
RPC to the public Internet.

Wait for full synchronisation:

```sh
./src/flopcoin-cli getblockchaininfo
```

Expect `"blocks"` ≈ `945648+`, `"verificationprogress": 1`, and
`"bestblockhash"` matching the live network.

## 3. Deposits

1. Generate a unique deposit address per user with
   `./src/flopcoin-cli getnewaddress <label>`.
2. Track payments with `./src/flopcoin-cli listtransactions` or subscribe to raw
   transactions via the mempool RPC (`getrawmempool` / `getrawtransaction`).
3. Credit after **6 confirmations** (recommended; adjust for risk. Coinbase outputs
   become spendable after **30 confirmations**).
4. Optional sanity checks: `validateaddress` (address format) and
   `gettxout <txid> <vout>`.

Development-fee transactions: between blocks 125000 and 600000 every coinbase carries a
second output paying `subsidy*10/100` to the dev address
`FLDe9sDaU63Y6GALoSAJfTJ8NtkR9goLok`. This is a consensus rule — do **not** flag those
second outputs as anomalous.

## 4. Withdrawals

Use `sendtoaddress` or `sendmany` from the hot wallet. Set a sane:
- `-maxtxfee` (default is already capped),
- `-paytxfee`/`-txconfirmtarget` for replacement-fee behaviour.

Example:

```sh
./src/flopcoin-cli sendtoaddress "Fxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" 100.0 "" "" true
```

Confirm encoded output formats: the daemon returns `CAmount` satoshis (base units) from
the JSON-RPC `amount` fields, and human-readable `amount` when using `generate`-style
helpers. Convert with `AmountFromValue` semantics (1 FLOP = 1e8 base units; the smallest
unit is commonly called a *florin*).

## 5. Synchronisation and safety

- Keep `-txindex=1` for historic lookups (`getrawtransaction` by txid).
- Back up `wallet.dat` regularly; never share keys.
- Monitor with `getnetworkinfo`, `getpeerinfo`, `getblockchaininfo`, `getmempoolinfo`.
- Use `-prune` only for archives that do not need transaction history.

## 6. Contact

For integration questions or public-announcement coordination:
`team@flopcoin.net` · <https://flopcoin.net>.