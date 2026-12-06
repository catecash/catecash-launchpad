# Node-validated Wrapped CATE direction

**Status:** selected conceptual architecture; no consensus specification, wire bytes, implementation, network upgrade height, backing claim, or live wrap/unwrap/swap exists. The older [CATL v0.1](cate20-launchpad-language-v0.1.md) and [native-CATE-pair v0.2](cate20-launchpad-economics-and-settlement-v0.2.md) remain inactive historical reviews. Their bytes are not wCATE instructions.

## 1. Ownership of rules

Wrapped CATE (`wCATE`) is proposed as a **distinct Catecash-native, node-validated wrapper feature**, not a standard CATE-20 v3 token and not an asset minted by token relays. Its future versioned WRAP and UNWRAP instructions remain **inscription records carried in Catecash transactions**, but nodes would recognize and validate them under new consensus rules. WRAP must lock actual native CATE and create corresponding node-valid wCATE. UNWRAP must prove the holder's right to spend or burn wCATE and release actual native CATE. An invalid wrapper instruction makes the entire transaction invalid: no native lock without issuance and no release without burn. This requires a scoped Catecash node/network upgrade. It is the user's selected direction, not a current chain feature; exact bytes are not yet chosen.

The proposed asset taxonomy has **one native gas coin and two different token types**:

| Asset | Authority | Proposed role |
| --- | --- | --- |
| Native CATE | Catecash consensus | Pays chain fees and is locked/released only through the future wCATE WRAP/UNWRAP primitive. |
| Wrapped CATE (`wCATE`) | Future Catecash node consensus | The only token intended to convert directly to/from native CATE; also the quote-side asset for CATE-20 markets. |
| CATE-20 tokens | Public inscription rules replayed by independent relays/indexers | User-created fixed-supply tokens, traded against wCATE, never directly against native CATE in the launchpad. |

```mermaid
flowchart LR
  C[Native CATE gas coin] <-->|node-validated WRAP / UNWRAP; not built| W[wCATE native wrapper token]
  W -.->|proposed cross-layer swap; atomicity open| T[CATE-20 inscription token]
  N[Catecash nodes] -->|validate native CATE| C
  N -->|validate wrapper state| W
  N -->|publish wCATE events| R[Independent CATE-20 relays]
  R -->|interpret CATE-20 and token-side swaps| T
```

The arrows describe intended responsibilities, not live operations. There is **no direct native CATE ↔ CATE-20 swap path** in this design. A CATE-20 relay may read node-validated wCATE state but cannot create wCATE or decide node validity.

Ordinary CATE-20 issuance, transfers, accounts, and token-side pool interpretation remain in optional, independently operated relays/indexers. Anyone may run one. Nodes do not import, call, or wait for token relays to validate blocks, mine, sync, or serve native CATE/wCATE. The flow is one-way for token interpretation: nodes publish canonical transaction and wCATE state/events; relays consume them read-only and deterministically interpret CATE-20 inscriptions. Relay disagreement cannot change node-valid wCATE or native CATE.

## 2. WRAP and UNWRAP proof obligations

The future node rule must identify the exact native CATE input/output or escrow state, amount, unique deposit, owner, and corresponding wCATE issuance for WRAP. It must reject an invalid WRAP before its claimed lock/issuance becomes canonical. The future UNWRAP rule must verify node-valid wCATE ownership and a unique spend or burn, then release the exact permitted native CATE amount to the authorized destination in the same consensus-valid operation. A plain inscription or relay-reported balance cannot authorize release: otherwise a forged burn could drain escrow. Node-validated wrapped outstanding supply must be reconciled with enforceably locked native CATE under a published unit conversion and fee rule.

The exact UTXO/receipt representation, 1:1 unit conversion, fees, escrow control or keyless mechanism, supply cap, confirmation policy, authentication, replay protection, reorg rollback, payout failure, and upgrade activation are **unresolved**. Do not claim wCATE is currently backed or redeemable until the chain design and tests prove it. A node must not depend on CATE-20 indexers for WRAP or UNWRAP validity.

## 3. wCATE/CATE-20 swap boundary

All proposed launchpad trading pairs use node-valid wCATE against a CATE-20 token, not native CATE directly. Independent relays can check token-side balances, nonces, deadlines, pool arithmetic, ordering, and node-published wCATE events. But a relay cannot reverse a node-valid wCATE movement when the CATE-20 inscription is inert. Conversely, a token-side balance change alone cannot move node-valid wCATE. **Cross-layer atomicity is not solved.** No wCATE/CATE-20 swap may be labeled settled or activated until a separate design proves that the node-side wCATE movement and token-side CATE-20 transition either both happen or both fail, including same-block nonce races and reorgs.

For example, Alice signs a proposed swap of 100 wCATE for `AAA` with token nonce 4. If an earlier confirmed token transaction consumes nonce 4, independent relays must ignore the `AAA` swap. If the carrier nevertheless moved 100 node-valid wCATE, the relay cannot return it. The current design must prohibit such a live path; a quote or successful node transfer is not proof of a settled swap. An invalid token inscription changes no CATE-20 overlay state, but it does not undo a chain-valid native/wCATE movement or the transaction fee.

A valid future immediate swap cannot be retroactively canceled; a future orderbook CANCEL could only affect unfilled quantity under separately versioned rules. On a chain reorganization, nodes roll back orphaned native/wCATE effects and relays roll back orphaned token interpretations, then both replay the canonical branch. A refund outside a reorg would be a new valid transaction, not a relay reversal.

## 4. Compatibility and next design gates

Current [CATE-20 v3](https://github.com/catecash/catecash-token/blob/main/SPEC.md) deployment fixes 42 billion display units and makes later mint inert. Node-valid redeemable wCATE therefore cannot be relabeled as a normal v3 token. The existing [CATD DEX draft](https://github.com/catecash/catecash-dex/blob/main/SPEC.md) accepts two v3 CATE-20 tokens; it cannot trade node-valid wCATE unchanged. A future integration must define wCATE identity, units, eligible pairs, independent relay proof of node events, and conservation across the node/token boundary without silently changing CAT2/CATD semantics.

Before any wire specification or activation, independently review: (1) WRAP/UNWRAP consensus state and exact native escrow conservation; (2) node verification of wCATE ownership, unique burn, and payout; (3) the mechanism for atomic wCATE/CATE-20 swap acceptance; (4) canonical block-order, conflict, expiry, reorg, fee, and failure vectors; and (5) ordinary node operation when all CATE-20 relays are absent. Do not implement or deploy the wrapper or activate swaps from this conceptual document alone.

**Alternative considered:** a staked/reputation clearing house would keep existing node rules but introduce reserve custody, redemption counterparty risk, and governance. It is not the selected design. Stake or reports would not themselves guarantee a native CATE payout.
