# value-fidelity-leg — PR files for TMerlini/hack-ens-recovery

Adds the value-fidelity guard: the third Layer 1 leg closing the VALUE half of
the adversarial-`a` gap. verifyScopeComplete (236b66a) closed the coordinate half;
this closes the value half.

## What goes where

Drop these into `scope-contestation-demo/contracts/`:

| File in this zip           | Destination                     | Action  |
|----------------------------|---------------------------------|---------|
| src/IResolutionCommitment.sol | src/                         | ADD     |
| src/ResolutionCommitment.sol  | src/                         | ADD     |
| src/Layer2PreCheck.sol        | src/Layer2PreCheck.sol       | REPLACE |
| test/ContestFlow.t.sol        | test/ContestFlow.t.sol       | REPLACE |

## Run

```
cd scope-contestation-demo/contracts
forge test -vv
```

Expected: **9/9 green**. Tests 1–7 are Tiago's existing suite (adapted for the new
Layer2PreCheck constructor). Tests 8–9 are the value-fidelity tests:

- `test_contest_valueFidelity_adversarialA_reverts`  — the key test: a
  coordinate-complete `a` with adversarial values (boundary-split 3-3-1) passes
  guards 1–2 but is rejected by guard 3.

- `test_contest_valueFidelity_fullHappyPath_separates` — honest `a` committed at
  resolution time; genuine absent X; all four guards pass; separated = true.

## Guard order (final)

```
verifyAbsence → verifyScopeComplete → verifyValueFidelity → isolation → classify
```

All are require() — they revert, never encoded in `separated`.

## Layer2PreCheck constructor change

```solidity
// before (236b66a)
constructor(IScopeContestation _scope)

// after (this PR)
constructor(IScopeContestation _scope, IResolutionCommitment _resolution)
```

Two-phase market lifecycle:
1. `commitScope()` — at market creation (before readings exist)
2. `commitResolution()` — at resolution time (after readings final, before outcome published)
3. `contest()` — any time after resolution

## Pre-outcome MUST

`commitResolution()` MUST be called before the outcome is published.
An observation commitment (ERC-8281) carries this property for free — use it as
the commitment vehicle for production deployments. `ResolutionCommitment.sol` is
the type-2 reference impl for off-chain readings; a type-1 (chain-native) impl
recomputes values from chain state directly (no resolutionRoot needed — Fede's offer).

## What this does NOT close

Source authenticity (are the committed readings from the real sources?) is the
oracle / zkTLS layer — orthogonal to this guard. This guard closes "does `a`
reproduce the committed readings?" not "are those readings authentic?"

---

## Type-1 (chain-native) reference impl — `ChainNativeResolution`

The second reference impl of `verifyValueFidelity`, paired with the type-2 `ResolutionCommitment`.
Same `IResolutionCommitment` interface, same verdict guarantee ("X was material to THE resolution");
the difference is purely WHERE the readings live and therefore HOW value-fidelity is proven.

- **type-2 (off-chain):** chain can't recompute the readings → `a` is checked against a pre-outcome
  `resolutionRoot` commitment.
- **type-1 (chain-native, this impl):** the readings ARE on-chain → no value commitment to carry;
  `verifyValueFidelity` RECOMPUTES each declared source's value from its on-chain reading at a pinned
  block and requires it equals `a`'s value. The recompute analog of `verifyAbsence ↔ verifyScopeComplete`.

The block pin lives in the impl's own commitment (`commitChainSource(scopeId, reader, blockPin)`), so the
`verifyValueFidelity(scopeId, a)` signature — and the `IResolutionCommitment` interface — does **not**
fork between the two impls. Pre-outcome MUST is satisfied structurally: the chain at a pinned, already-mined
block is immutable, so a committer can't fudge values after the outcome.

### What goes where (drop into `scope-contestation-demo/contracts/`)

| File                                  | Destination | Action |
|---------------------------------------|-------------|--------|
| src/IChainReadings.sol                | src/        | ADD    |
| src/ChainNativeResolution.sol         | src/        | ADD    |
| test/ChainNativeValueFidelity.t.sol   | test/       | ADD    |

### Run

```
forge test
```

Expected: **12/12 green** — the existing 9 plus 3 type-1 tests, both reference impls coexisting:

- `test_type1_valueFidelity_adversarialA_reverts` — the same boundary-split 3-3-1 adversarial `a`, now
  rejected by recompute-from-chain (real 6-1 WIN on-chain ≠ fabricated values) instead of a committed root.
- `test_type1_valueFidelity_fullHappyPath_separates` — honest `a` reproduces the chain readings; a genuine
  absent X is material; all four guards pass; separated = true.
- `test_type1_commitResolution_reverts_useChainSource` — interface conformance (chain-native pins a source,
  not a value root).

Source-authentication (zkTLS / input-provenance) is orthogonal and only relevant to type-2; for
chain-native readings the chain is the source.
