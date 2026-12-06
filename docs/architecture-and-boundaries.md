# CATE Launchpad architecture and boundaries

**Status:** review draft. This document describes the node/token separation and the selected [node-validated wCATE direction](wcate-node-wrapper-direction.md). That distinct native wrapper requires a future Catecash network upgrade; it is not implemented or active. Ordinary CATE-20 interpretation remains independent. The [v0.2 native-pair economics](cate20-launchpad-economics-and-settlement-v0.2.md) and earlier [v0.1 language](cate20-launchpad-language-v0.1.md) remain inactive historical drafts.

## 1. Conceptual model

Wallets create and sign Catecash transactions containing CATE-20 inscriptions. Catecash nodes validate, relay, mine, store, and serve the carrier transactions under chain rules. Nodes do **not** decide whether an ordinary CATE-20 inscription is a valid token operation. Optional, independently run relays/indexers read the public confirmed chain and apply token rules in deterministic block and transaction order. This is a **one-way dependency for CATE-20**: nodes produce ordinary chain data; token processes consume it read-only. Nodes never call, wait for, import, or require token services to validate blocks, mine, sync, relay transactions, or serve native CATE. An invalid token inscription can remain in a valid chain transaction, but it changes no CATE-20 overlay state in a conforming indexer. A wallet may consult any indexer or replay the rules itself; no indexer approval, attestation, secret, or privileged operator is part of token validity. The distinct future wCATE wrapper is node-validated, as described in section 2.

The normal Catecash chain and wallet must keep working when every CATE-20 service is absent, down, stale, overloaded, or in disagreement with another indexer. CATE-20 validity belongs only to the interpretation layer and never feeds back into node validity. CATE-20 balances and hypothetical token-side pool reserves are interpretation-layer data. Native CATE remains the chain asset represented by real transaction inputs and outputs; the proposed wCATE wrapper would be separate node-valid state.

The selected two-stage route works in both directions **only if both future stages are separately designed and activated**:

```mermaid
flowchart LR
  T[CATE-20 inscription token] <-->|independent relay swap; atomicity open| W[wCATE node-valid wrapper token]
  W <-->|node-validated WRAP / UNWRAP; not implemented| C[Native CATE gas coin]
```

The first leg belongs to CATE-20 interpretation; the second belongs to future Catecash node consensus. They are separate validation domains, **not** a single atomic end-to-end CATE-20/native-CATE transaction. Cross-layer failure and recovery rules, especially when one leg succeeds and the other fails or is reorged, remain to be specified. Native CATE is never the direct launchpad swap pair.

| Component | Proposed responsibility | Boundary |
| --- | --- | --- |
| Catecash nodes | Validate real native CATE reserve locking, wCATE ownership and outstanding supply, WRAP issuance, UNWRAP burn and native payout, and rollback/replay of those effects on chain reorganization. All wCATE rules require a future consensus upgrade. | Never consult CATE-20 relays to decide block validity. |
| Independent CATE-20 relays/indexers | Validate CATE-20 inscriptions and token balances, interpret token-side wCATE/CATE-20 swaps from confirmed chain order, and consume public node-valid wCATE state/events. | Cannot mint/burn node-valid wCATE, release CATE, or reverse a node-valid movement. |

The interface between them is public confirmed chain data and future wCATE state/events, not relay approval. A wCATE/CATE-20 swap is blocked until a separate protocol proves its node and token sides atomic.

To prevent redemption of CATE that was never wrapped, future nodes must maintain consensus-verifiable locked native reserve, total outstanding wCATE, and wCATE ownership or independently verifiable spend proofs. WRAP must lock actual CATE and issue the equal wCATE amount atomically. UNWRAP must authenticate the current owner, consume units exactly once, and release the equal native amount atomically. Nodes reject an invalid signature, wrong network, replay, duplicate burn, insufficient ownership, reserve shortfall, or amount mismatch. Fees are separate from the locked amount; after each accepted transition, outstanding wCATE must equal locked native CATE in the chosen base units. If a relay-interpreted swap changes who owns wCATE, the new owner's right to unwrap must still be provable to nodes without trusting that relay. A node-verifiable transfer leg or independently verifiable proof is a separate unsolved gate.

## 2. Node/token boundary and wrapper exception

Ordinary CATE-20 rules must not modify or require modifications to Catecash node consensus, transaction validity, mining, P2P behavior, chain storage, or native CATE balance rules. CATE-20 interpretation runs in optional separate wallet and relay/indexer processes using documented interfaces to read confirmed chain data. It does not sit in a block-validation, mining, peer-relay, or normal wallet-send critical path. The distinct wCATE WRAP/UNWRAP feature is the selected **scoped consensus exception**: it would require a separately specified node/network upgrade for native CATE locking, wCATE ownership and burn, and native release. It must never rely on a CATE-20 relay's balance or approval. Nothing here is implemented or activated.

The invalidity boundary differs even though **both kinds of instruction are inscription-based**. Ordinary CATE-20 records are interpreted by relays and can be inert **after** an otherwise valid carrier transaction is mined. Future versioned WRAP and UNWRAP inscription records would be carried in Catecash transactions but **recognized and validated by nodes** under new consensus rules. A wrapper transaction must be all-or-nothing at chain validity level: if its record, owner authorization, amount, reserve condition, or wrapped burn proof is invalid, nodes reject the entire transaction. Native CATE must never lock without corresponding node-valid wCATE issuance or release without node-verified wCATE burn. Accepting a native deposit while merely ignoring invalid wrapper metadata would recreate the user's loss scenario. Exact carrier bytes come after the conceptual and logical design; these are future requirements, not current behavior.

That remains the boundary for **ordinary CATE-20 token interpretation**. The selected [wCATE direction](wcate-node-wrapper-direction.md) is an explicit scoped exception for a distinct node-valid native wrapper, requiring a network upgrade. It does not let a CATE-20 relay feed validity decisions back into a node. Node-validated WRAP/UNWRAP and independently interpreted CATE-20 swaps require separate specifications; cross-layer swap atomicity remains open.

Node access from a token process must be bounded: operators can limit RPC concurrency and request rate independently of node operation; scanners use sequential checkpoints, retry with backoff on errors or rate limits, and may lag or stop without delaying block validation or chain sync. A token process must not require the node to wait for its state, call back into it, or persist its database. It must derive state from public chain data rather than from a privileged relay snapshot. An implementation must document its RPC limits and demonstrate that stopping or overloading the token service does not stop an ordinary node or wallet transaction flow. These limits protect the node; they are not token consensus parameters.

Ordinary signed transactions may still pay native CATE fees or transfer native CATE through the chain. The non-interference requirement means **token interpretation itself** never creates, freezes, debits, credits, or redirects native CATE at consensus level.

## 3. Logical interpretation rules

1. Pin the network genesis and protocol version. Read only canonical confirmed blocks through existing interfaces. Replay blocks by height and transactions in their serialized block order. Roll back and replay on a reorganization.
2. Classify every CAT2/CATD/CATL-looking output in a transaction before applying a record. Multiple protocol records in one transaction or concatenated in one blob make that transaction inert for token interpretation. There is no partial batch application.
3. Verify exact encoding, first-input P2PKH signer and `SIGHASH_ALL`, account nonce, deadline, ticker collision, token balances, integer arithmetic, and every published operation precondition. The first accepted conflicting transaction in a block changes state; a later conflicting one is inert. A failed check changes no token or pool state and consumes no nonce.
4. Any assertion involving native CATE must be checked against actual spent UTXOs and transaction outputs. An amount written in an inscription is a request or bound, never proof that value moved. Independent indexers using the same canonical data and version must reach identical accepted/inert decisions; relay preference cannot change them.
5. Separate `canonical CATE-20 inscription`, `valid token interpretation`, `node-valid wCATE movement`, `observed native CATE output`, and `settled cross-layer exchange` in APIs and wallet language. None alone proves a wCATE/CATE-20 swap settled on both layers.

## 4. Cancellation, failure, and reorganization

“Canceled” must name **what** was canceled. A wallet intent, an indexer operation, a confirmed chain payment, and a future unfilled order are different things:

| Stage | Token interpretation | Native CATE consequence | Meaning of cancel or reversal |
| --- | --- | --- | --- |
| Signed or submitted, not mined | No canonical token state change. A quote and mempool display are provisional. | No confirmed payment or fee yet. A signed transaction already shared with peers may still be mined. | The wallet can stop submitting its local intent; it cannot guarantee that an already broadcast transaction is canceled. Any conflicting spend follows ordinary chain rules and has no CATL guarantee. |
| Mined transaction, invalid or inert CATE-20 inscription | No token, token-side pool, ticker, or nonce transition **ever applied** on that canonical branch. | Every actual native CATE output/fee and any independently node-valid wCATE movement still occurred. | There is no token transition to undo. A relay cannot reverse node-valid movement. This is why cross-layer swaps remain inactive. |
| Valid confirmed immediate wCATE/CATE-20 swap, if future cross-layer atomicity is proved | Both the node-side wCATE movement and token-side transition would apply, subject to reorg. | The carrier may pay a native CATE network fee; no direct native CATE/token swap is performed. | A later “cancel” inscription cannot retroactively reverse a completed fill. This case is hypothetical and not active. |
| Unfilled order in a **future, separately versioned orderbook** | A signed CANCEL could remove only the unfilled remainder when reached in confirmed transaction order. Earlier fills stay applied. | Any native payment already made stays made; cancel is not a refund. | No CANCEL opcode exists in CATL v0.1 or v0.2. Its authorization, nonce, ordering, partial-fill, and expiry rules require a new specification. |
| Chain reorganization | Roll back interpretations from orphaned blocks and replay the replacement canonical blocks in order. A re-mined record is checked again. | Native CATE outputs and fees on the orphaned branch likewise cease to be canonical; replacement-chain effects take their place. | This is chain replacement, not a discretionary relay cancellation. Independent indexers must agree on the new canonical state. |

**Cross-layer safety case:** Alice proposes to trade 100 node-valid wCATE for ticker `AAA` using token nonce 4. An earlier confirmed token record consumes nonce 4. Every conforming indexer must mark Alice's token-side swap inert and credit zero `AAA`. If a node-valid wCATE transfer happened anyway, the relay cannot reverse it. A cross-layer trade must therefore stay inactive until a mechanism binds node-side wCATE movement to token-side acceptance. If the carrier only paid a native CATE fee, that fee also remains paid.

**Historical native-pair failure:** Alice signs a BUY inscription in an otherwise valid transaction that pays 10 native CATE to an address, but an earlier transaction consumes its token nonce. The indexer ignores the BUY while the chain payment and fee still occur. A relay cannot take that CATE back; any refund requires a new real transaction. This is why the older direct native-CATE/token pair is inactive and not the selected trading pair.

Acceptance criteria for any wallet or relay display: show unmined, mined-inert, confirmed-applied (only for an actually active cross-layer protocol), and reorged states separately; show actual native CATE outputs and node-valid wCATE movements independently of token outcome; never promise an automatic refund or reversal after an inert inscription; and never describe a filled swap as cancelable. A future orderbook must test cancel-before-fill, fill-before-cancel, partial fill, duplicate cancel, expiry, and reorg in canonical transaction order.

## 5. Native CATE pool limit under this boundary

A keyless constant-product pool for native CATE requires an enforceable way to retain actual CATE and pay a later arbitrary valid seller. Current inscription replay cannot create or spend such a UTXO. An indexed number called a CATE reserve does not fund a SELL output. A conventional pool address has a controller; an anyone-can-spend output can be taken without following the price rule. An otherwise valid transaction can pay CATE even when its inscription is inert due to an earlier nonce, ticker, balance, or deadline conflict. The node correctly accepts the ordinary transaction and does not undo the native movement when an indexer rejects the token operation.

The older native-CATE LAUNCH/BUY/SELL AMM is not settled or activated and is **not the selected trading pair**. The v0.2 formulas are historical *quotes and conditional state calculations*, not spendable native reserves or a promise of redemption. Wallets must not ask users to fund a supposed keyless native pool or describe an inscription-only SELL as a paid CATE withdrawal. The selected design uses node-valid wCATE as the quote asset and keeps ordinary CATE-20 rules in independent relays. The separate wrapper node upgrade and cross-layer swap atomicity both remain unspecified and inactive.

The selected [node-valid wCATE direction](wcate-node-wrapper-direction.md) does not reactivate that native-CATE pair. It establishes no live wCATE issuance, redemption, or swap. Node-valid wCATE movement and token-side interpretation can diverge until a cross-layer atomic mechanism is specified.

## 6. Review gates

An implementation may ship wallet encoding and independent quote/replay tools only with inactive status and clear distinction between node-valid wCATE, token interpretation, and a settled cross-layer trade. Before any wCATE backing or redemption claim, reviewers need a node consensus specification for exact native lock, node-valid wrapper ownership/burn, and authorized native payout. Before activating a wCATE/CATE-20 swap, reviewers also need a mechanism proving the node-side movement and token-side decision cannot diverge, with conflict and reorg vectors. Until then, keep wrapping and swapping inactive.

## 7. Reference models and limits

[Counterparty's protocol specification](https://docs.counterparty.io/docs/advanced/protocol/) is the closest architectural analogue: Bitcoin transactions publish embedded protocol messages, while separate Counterparty software parses them in chain order into an asset ledger. Its specification explicitly distinguishes Bitcoin amounts and outputs from its overlay messages, and treats matches involving BTC as pending until a separate BTC payment appears because BTC cannot be escrowed by that overlay. CATE Launchpad adopts the separation and deterministic replay idea, not Counterparty's particular encoding, assets, or trading rules. Counterparty does not solve a keyless native CATE AMM for Catecash.

The [Ordinal Theory FAQ](https://docs.ordinals.com/faq.html) is a narrower illustration of assigning meaning to ordinary base-chain transactions without changing base-chain rules. Ordinal tracking and inscriptions are not a model for CATL token supply, nonce validation, or native pool settlement. Both references reinforce this document's one-way boundary: token interpretation may depend on chain data, while ordinary node operation never depends on a token interpreter.
