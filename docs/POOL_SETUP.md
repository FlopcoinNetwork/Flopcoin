# Pool Setup Guide — Flopcoin

Guide for mining pool operators who want to connect a Stratum/merge-mining backend to a
Flopcoin Core node. Applies to **Flopcoin Core v2.0.1.0**.

## 1. Node configuration for pools

```sh
./src/flopcoind -daemon -server=1 \
  -rpcuser=poolrpc \
  -rpcpassword=<long-random-password> \
  -rpcallowip=<pool-server-ip> \
  -gen=0 \
  -maxconnections=60
```

Make sure the node is fully synced and has at least a few outbound peers, otherwise
`getblocktemplate` will not produce templates (`-miningrequirespeers=1` default).

## 2. Block reward and the developer fee

From block `125000` to block `600000` (exclusive) Flopcoin enforces a **10% developer
fee on the block subsidy**:

```
subsidy    = GetFlopcoinBlockSubsidy(height)
total      = subsidy + fees
devFee     = subsidy * 10 / 100
minerReward = total - devFee
```

- Sub-sidy schedule (simplified rewards): `500000 * COIN >> halvings` per
  100,000-block interval; constant `10000 FLOP` from block `600000`.
- The coinbase **must** contain exactly one output paying `devFee` to
  `FLDe9sDaU63Y6GALoSAJfTJ8NtkR9goLok` on mainnet, with `nValue == devFee`.
  A block that omits or mispays this output is rejected (`bad-devfee`).

### getblocktemplate helper

`getblocktemplate` already reports the required fields:

```json
{
  "devfee": { "payee": "FLDe9sDaU63Y6GALoSAJfTJ8NtkR9goLok", "amount": 1000000000000 },
  "devfee_payments_running": true,
  "devfee_percentage": 10,
  "devfee_start_height": 125000,
  "devfee_end_height": 600000
}
```

Use `amount` from this field for the second coinbase output.

## 3. Coinbase construction

```
vout[0]: minerReward    -> pool address
vout[1]: devFee         -> dev address (only while devfee_payments_running)
```

After block `600000`, do **not** add a dev-fee output (`devfee_payment_ended: true`).

Subsidy examples:

| Height range | Subsidy per block |
|---|---|
| 0 – 99,999 | 500000 FLOP |
| 100,000 – 199,999 | 250000 FLOP |
| ... | halving each 100,000 |
| 600,000+ | 10000 FLOP (constant) |

> Historical note: blocks before the v2 fork (height < 125000) used a deterministic
> *random-reward* scheme derived from the previous block hash. Templates for those
> heights are no longer produced on mainnet.

## 4. AuxPoW / merge-mining

- Chain ID: `0x00A3 (163)`, strict chain-ID enforcement after the AuxPoW activation at
  block `110000`.
- `getauxblock` / `createauxblock` / `submitauxblock` are available for merge-miners.
- AuxPoW parent chains (e.g. Scrypt merge-mining partners) place the merged-mining
  header in the coinbase with the `fabe 4d 4d` magic.

## 5. Submitting and monitoring

```sh
./src/flopcoin-cli getblocktemplate
./src/flopcoin-cli submitblock <blockhex>
./src/flopcoin-cli getmininginfo
```

- `"stakeweight"` is not used; PoW only.
- Keep an eye on `getnetworkhashps` for global hashrate context.
- Confirmations for payouts: coinbase maturity is 30 blocks.

## 6. Contact

For pool announcement or template/API questions: `team@flopcoin.net` ·
<https://flopcoin.net>.