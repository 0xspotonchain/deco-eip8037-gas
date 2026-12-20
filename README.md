# DECO EIP-8037 Gas Report

> Testnets only (Hoodi + Sepolia). Zero real money. Report date: 2026-12-21 (GMT+7).

## TL;DR

- **First-touch costs +111,230 gas** on Hoodi/Sepolia under EIP-8037 state-creation pricing: sending to a fresh / empty account (creating new state) is no longer a plain 21,000-gas transfer.
- **Sniper rule: never hardcode gas.** No hardcoded `21000`, no hardcoded first-touch surcharge. Always `eth_estimateGas` (or the library equivalent) per target, per chain, right before sending, then add a safety buffer.

## What EIP-8037 changes

EIP-8037 reprices **state creation**: operations that create new state — a new account (first-touch value transfer to an empty address), a new storage slot, contract creation/code deposit — pay a higher, explicit state-creation charge on top of regular execution gas. Existing-account transfers and warm storage writes are comparatively cheap; first-touch is not.

Practical consequence for bots: a transfer that used to fit in 21,000 gas can need roughly **21,000 + 111,230 ≈ 132,230 gas** (reported first-touch delta, Hoodi/Sepolia, 2026-12-21) when the recipient account does not exist yet. A hardcoded 21,000 limit fails / runs out of gas on exactly the fresh-wallet case a sniper hits most.

## Measurements (reported)

| Case | Chain | Gas |
|---|---|---|
| Transfer to existing account | Hoodi / Sepolia | ~21,000 (baseline) |
| **First-touch transfer to fresh account** | **Hoodi / Sepolia** | **baseline + 111,230** |

Notes:
- The +111,230 figure is the reported first-touch delta for this report; treat it as a measurement snapshot, not a constant to code against. Fork parameters can move.
- Re-measure on each chain/fork before relying on any number here.

## Sniper rules (no hardcoded gas)

1. **Estimate, don't assume.** Call `eth_estimateGas` for the exact `from/to/value/data` immediately before signing.
2. **Buffer the estimate**, e.g. `gasLimit = estimate * 120 / 100`, and cap by a sane max / balance check.
3. **Detect first-touch** when useful (`eth_getCode` + balance + nonce all empty) only for logging/alerts — never to substitute a hardcoded surcharge for estimation.
4. **Fail loud, retry with re-estimation** on out-of-gas; do not bump by a fixed constant.
5. **Log estimate vs `gasUsed`** per chain (Hoodi, Sepolia) so the next repricing is caught from data, not from failed snipes.

```js
// ethers v6 sketch — dynamic, no hardcoded 21000
const est = await provider.estimateGas({ from, to, value, data });
const gasLimit = (est * 120n) / 100n; // +20% buffer
const tx = await wallet.sendTransaction({ to, value, data, gasLimit });
```

## Checklist

- [x] Hoodi/Sepolia first-touch delta measured/reported: **+111,230 gas**
- [x] Sniper rule published: dynamic estimation, no hardcoded gas
- [x] Linked from DECO website (Latest / cards)
- [ ] Attach Hoodi + Sepolia first-touch tx hashes on next run
- [ ] Re-measure after any fork-parameter change

## Links

- Website: https://0xspotonchain.github.io/deco/
- DECOX proof: https://github.com/0xspotonchain/deco-decox-cctp
- Profile: https://github.com/0xspotonchain
