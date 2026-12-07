# Unit test triage (`make check`), v2.0.2.0

Source: GitHub Actions workflow `Unit tests` (run 47818261131, commit 00f5b1a, Linux x86_64, `--with-gui=no`).
Result: **256 test cases, 218 failures** in 12 tests. The count is the same as in the previous (v2.0.0.0 era) build,
so these failures are **not new** and were not caused by the v2.0.1.0/v2.0.1.1 changes.
Rules: tests are not disabled; consensus code is not changed to make a test pass; a test vector is changed only when
the test is proven wrong.

| Suite / test | Failures | What fails | Class | Status of the cause |
|---|---|---|---|---|
| `base58_tests/base58_keys_valid_parse` | 68 | address and WIF vectors rejected (`!IsValid`, `addrType mismatch`) | Outdated test data | Hypothesis: vectors are the upstream Dogecoin set (address prefix `D`, pubkey 0x1e); Flopcoin uses pubkey 35, script 22, WIF 158. To verify: regenerate vectors with Flopcoin prefixes (`contrib/testgen`). |
| `base58_tests/base58_keys_valid_gen` | 31 | generated address differs from vector | Outdated test data | Same as above |
| `key_tests/key_test1` | 4 | `addr.Get() == pubkey.GetID()` fails | Outdated test data | Same hard-coded upstream addresses and keys |
| `miner_tests/CreateNewBlock_validity` | 101 | `ProcessNewBlock` returns false for the test blocks | Test fixture vs. chain params (needs investigation) | Hypothesis: hard-coded nonces and extra-nonces precomputed for other proof-of-work parameters. **Must be checked against consensus code before any change.** |
| `flopcoin_tests/subsidy_first_100k_test`, `subsidy_100k_145k_test` | 2 | expected total subsidy differs (e.g. 5489417443800000000 vs 5000734615500000000) | Outdated expectation | Hypothesis: expected values come from the upstream random-reward schedule; Flopcoin has its own schedule (halving 100000, dev fee). Verify against `GetFlopcoinBlockSubsidy` and the real chain (blocks already mined are the reference). |
| `flopcoin_tests/hardfork_parameters` | 7 | fork parameter checks | Outdated expectation / needs investigation | Compare with real fork heights (AuxPoW 110000, V3 111000, V2_0 125000). |
| `flopcoin_tests/get_next_work_*` | 2 | retarget results differ | Outdated expectation | Upstream difficulty numbers vs. Flopcoin retarget rules. |
| `pow_tests/get_next_work`, `get_next_work_lower_limit_actual` | 2 | Bitcoin-style retarget values differ | Outdated expectation | Same |
| `DoS_tests/DoS_bantime` | 1 | `!connman->IsBanned(addr)` fails | Needs investigation | Possible timing/clock dependent test; reproduce locally in CI. |

## Facts that protect consensus
- The real chain is the reference: the genesis, checkpoints and blocks 125000, 600000 and 900000 are identical on both
  project nodes (checked 2026-12-07), and the mainnet runs v2.0.0.0, v2.0.1.0 nodes together. Failing test vectors do
  not prove a consensus bug; they show that vectors were never adapted after the fork from the upstream tree.
- Nothing in `validation.cpp`, `pow.cpp`, `flopcoin.cpp`, `consensus/` is changed by this work.

## Plan (one change per commit, each reviewed)
1. Regenerate base58/key vectors with Flopcoin prefixes (130 failures). Test-only change, verified with the generator.
2. Investigate `miner_tests/CreateNewBlock_validity` (101 failures) with the full log and decide: fixture update or a real defect.
3. Re-derive the subsidy and retarget expectations from the actual chain data (`flopcoin_tests`, `pow_tests`).
4. Reproduce `DoS_bantime` separately.
