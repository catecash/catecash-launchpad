# CATE Launchpad architecture and boundaries

**Status:** review draft. This document fixes the project boundary before any logical or wire protocol is activated. Read it before the [v0.2 candidate economics](cate20-launchpad-economics-and-settlement-v0.2.md) and the earlier [v0.1 language](cate20-launchpad-language-v0.1.md). Neither version is active on a Catecash network.

## 1. Conceptual model

Wallets create and sign otherwise ordinary Catecash transactions containing token inscriptions. Catecash nodes validate, relay, mine, store, and serve those transactions under existing chain rules. Nodes do **not** decide whether an inscription is a valid token operation. Optional, independently run relays/indexers read the public confirmed chain and apply the published token rules in deterministic block and transaction order. This is a **one-way dependency**: nodes produce ordinary chain data; token processes consume it read-only. Nodes never call, wait for, import, or require token services to validate blocks, mine, sync, relay transactions, or serve native CATE. An invalid inscription can remain in a valid chain transaction, but it changes no token, pool, ticker, or nonce state in a conforming indexer. A wallet may consult any indexer or replay the rules itself; no indexer approval, attestation, secret, or privileged operator is part of token validity.

The normal Catecash chain and wallet must keep working when every token service is absent, down, stale, overloaded, or in disagreement with another indexer. Token-specific validity belongs only to the interpretation layer and never feeds back into node validity. Token balances and hypothetical pool reserves are interpretation-layer data. Native CATE remains the chain asset represented by real transaction inputs and outputs.

## 2. Hard node non-interference requirement

This project must not modify or require modifications to Catecash node consensus, transaction validity, mining, P2P behavior, chain storage, native CATE balance rules, or required node deployment and configuration. Token features run only in optional separate wallet and relay/indexer processes. They use existing documented node interfaces to read confirmed blocks, transactions, and spent-output data. They do not sit in a block-validation, mining, peer-relay, or wallet-send critical path of a normal node. A node need not install or enable token code.

Node access from a token process must be bounded: operators can limit RPC concurrency and request rate independently of node operation; scanners use sequential checkpoints, retry with backoff on errors or rate limits, and may lag or stop without delaying block validation or chain sync. A token process must not require the node to wait for its state, call back into it, or persist its database. It must derive state from public chain data rather than from a privileged relay snapshot. An implementation must document its RPC limits and demonstrate that stopping or overloading the token service does not stop an ordinary node or wallet transaction flow. These limits protect the node; they are not token consensus parameters.

Ordinary signed transactions may still pay native CATE fees or transfer native CATE through the chain. The non-interference requirement means **token interpretation itself** never creates, freezes, debits, credits, or redirects native CATE at consensus level.

## 3. Logical interpretation rules

1. Pin the network genesis and protocol version. Read only canonical confirmed blocks through existing interfaces. Replay blocks by height and transactions in their serialized block order. Roll back and replay on a reorganization.
2. Classify every CAT2/CATD/CATL-looking output in a transaction before applying a record. Multiple protocol records in one transaction or concatenated in one blob make that transaction inert for token interpretation. There is no partial batch application.
3. Verify exact encoding, first-input P2PKH signer and `SIGHASH_ALL`, account nonce, deadline, ticker collision, token balances, integer arithmetic, and every published operation precondition. The first accepted conflicting transaction in a block changes state; a later conflicting one is inert. A failed check changes no token or pool state and consumes no nonce.
4. Any assertion involving native CATE must be checked against actual spent UTXOs and transaction outputs. An amount written in an inscription is a request or bound, never proof that value moved. Independent indexers using the same canonical data and version must reach identical accepted/inert decisions; relay preference cannot change them.
5. Separate `canonical inscription`, `valid token interpretation`, `observed native output`, and `settled exchange` in APIs and wallet language. None of the first three alone proves a trustless native/token exchange.

## 4. Native CATE pool limit under this boundary

A keyless constant-product pool for native CATE requires an enforceable way to retain actual CATE and pay a later arbitrary valid seller. Current inscription replay cannot create or spend such a UTXO. An indexed number called a CATE reserve does not fund a SELL output. A conventional pool address has a controller; an anyone-can-spend output can be taken without following the price rule. An otherwise valid transaction can pay CATE even when its inscription is inert due to an earlier nonce, ticker, balance, or deadline conflict. The node correctly accepts the ordinary transaction and does not undo the native movement when an indexer rejects the token operation.

Therefore, within this project's **no-node-change** boundary, the proposed native-CATE LAUNCH/BUY/SELL AMM is not settled or activated. The v0.2 formulas are deterministic *quotes and conditional state calculations*, not spendable native reserves or a promise of redemption. Wallets must not ask users to fund a supposed keyless pool or describe an inscription-only SELL as a paid CATE withdrawal. A future consensus change would be a different project decision outside this architecture, not an assumed next step here. Any alternative that stays within this boundary must name its actual counterparty or trust and atomicity limits instead of calling it a trustless native pool.

## 5. Review gates

An implementation may ship wallet encoding and independent quote/replay tools only with inactive status and clear distinction between quotes and settled balances. Before any claim of native CATE settlement, reviewers need a construction that satisfies section 4 without violating section 2, plus transaction-level vectors proving the native outputs and token decision cannot diverge. If no such construction is found, keep the AMM operations inactive and make a separate product decision about a different trading model.

## 6. Reference models and limits

[Counterparty's protocol specification](https://docs.counterparty.io/docs/advanced/protocol/) is the closest architectural analogue: Bitcoin transactions publish embedded protocol messages, while separate Counterparty software parses them in chain order into an asset ledger. Its specification explicitly distinguishes Bitcoin amounts and outputs from its overlay messages, and treats matches involving BTC as pending until a separate BTC payment appears because BTC cannot be escrowed by that overlay. CATE Launchpad adopts the separation and deterministic replay idea, not Counterparty's particular encoding, assets, or trading rules. Counterparty does not solve a keyless native CATE AMM for Catecash.

The [Ordinal Theory FAQ](https://docs.ordinals.com/faq.html) is a narrower illustration of assigning meaning to ordinary base-chain transactions without changing base-chain rules. Ordinal tracking and inscriptions are not a model for CATL token supply, nonce validation, or native pool settlement. Both references reinforce this document's one-way boundary: token interpretation may depend on chain data, while ordinary node operation never depends on a token interpreter.
