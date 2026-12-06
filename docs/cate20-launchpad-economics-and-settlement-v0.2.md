# CATE Launchpad economics and settlement v0.2

**Status:** inactive historical review draft for a **direct native CATE/CATE-20 pair**. The selected direction is a [distinct node-valid wCATE wrapper and wCATE/CATE-20 trading pair](wcate-node-wrapper-direction.md). Read the revised [architecture boundary](architecture-and-boundaries.md) first. This document preserves a candidate CATL version 2 record and constant-product quote rules for review; it does **not** define wCATE, WRAP, UNWRAP, or cross-layer swap bytes. No LAUNCH, BUY, or SELL here is live or has an activation height. The [v0.1 language](cate20-launchpad-language-v0.1.md) remains unchanged and inactive; its version 1 LAUNCH fields must not be reinterpreted as version 2 fields.

For this historical CATL direct-pair proposal, the intended implementation surfaces were iOS and future Chrome wallets plus optional, independently deployed relays/indexers. Its token interpretation did not change node consensus, transaction validity, mining, P2P, chain storage, or native CATE balances. The newly selected, distinct wCATE wrapper would require a scoped node upgrade; this document does not specify it. CATE-20 tokens have only a ticker, exactly 42,000,000,000 display units at eight decimals (`S = 4,200,000,000,000,000,000` base units), and no later mint.

## 1. What the existing chain and indexer can prove

Catecash consensus checks that each transparent input spends a real UTXO under its locking script and that the transaction has a valid value balance and fee. The local Zebra code routes each transparent input to script verification in `zebra-consensus/src/transaction.rs` (`verify_transparent_inputs_and_outputs`) and computes the fee from spent UTXOs in `miner_fee`. The current CATE-20 indexer (`source/catecash-token/src/indexer.mjs`) separately extracts CAT2/CATD `OP_RETURN` records, identifies the first-input P2PKH signer, and replays token state in `src/chain-reducer.mjs`. CATD's `src/dex.mjs` reserves are **two indexed CATE-20 assets**, not native CATE UTXOs. Existing CAT2 v3 deployment credits all supply to its signer; CATL creation requires a different integrated reducer.

An indexer can verify a mined record's bytes, first-input signature and previous output, transaction order, deadlines and nonces, and the actual CATE amount and script of every transparent output. It cannot make an output spendable by a later seller, prevent an authorized keyholder from spending a payment elsewhere, or cause Catecash consensus to reject a transaction because a CATL balance or quote is wrong. A P2PKH pool address has a controlling key; an anyone-can-spend output can be taken without a valid trade; an `OP_RETURN` output cannot pay a seller. The inspected standard script/transaction path has no CATL-aware covenant that checks a successor pool output, token balance, price, and seller payout.

**Counterexample:** an indexer says the pool has 100 CATE, but its only state is an inscription balance. A SELL quotes 2 CATE to Alice. Unless a real UTXO owner contributes 2 CATE to that SELL transaction, there is no input from which its 2-CATE payout output can be funded. If Alice instead signs a BUY that pays 2 CATE to a conventional address and an earlier confirmed transaction consumed her CATL nonce, the chain payment still succeeds while the indexer must ignore her token BUY. An indexer cannot roll that payment back. Thus an indexed reserve, even with correct arithmetic and perfect replay, is **not** a trustless native CATE pool or atomic native/token settlement.

## 2. Status and safety boundary

Version 2 records below are **intents and quote inputs only** on current Catecash. A parser may display `canonical`, `quoted`, `invalid`, or `unsettled`; it must report `activated=false` and must not credit tokens, claim tickers, consume nonces, or advertise CATE as pooled. It must not ask a wallet to send CATE to a purported pool address. The formulas in section 3 and vectors in section 6 are conditional quotes. Under this historical **indexer-only direct-native-pair model**, they cannot establish settled native CATE trades. The selected [node-valid wCATE direction](wcate-node-wrapper-direction.md) does not activate this direct pair. No activation height may be set for it merely by configuring an indexer.

Two separate questions must be answered for every operation: (1) does the signed inscription pass deterministic CATL checks? (2) did the chain enforce the required native transfer atomically with that CATL transition? A positive answer to (1) is never a substitute for (2).

Anyone may run a CATL relay or indexer. No relay has a privileged key, approval vote, attestation role, canonical database, or authority to declare a trade settled. Given the same pinned genesis, protocol version and activation rules, and canonical confirmed blocks, independent implementations must derive identical accepted/inert decisions and state by replaying public chain data. Every native amount used for acceptance must be derived from spent UTXOs and the actual transaction outputs under a published rule; the `seedCate`, `buyCate`, `cateIn`, or `minCate` bytes are requests and bounds, not proof of payment. An independently checkable output amount still does not establish that a keyless pool can retain and later pay that value, as section 1 explains.

## 3. Integer pricing and launch initialization

Use token base units and native zatoshis only. Define `F = 9970`, `D = 10000`, a 30-basis-point input fee retained in the pool, and floor division `⌊n/d⌋` for nonnegative integers with positive denominator. Use arbitrary-precision intermediates; no floating-point decisions. Require every resulting serialized balance and reserve to fit u64, native values to fit chain money range, token reserve to remain at least one base unit, and native reserve to remain at least `N = 100,000,000` zatoshis (one display CATE). This minimum is a **candidate launch parameter**, not a current chain rule.

For LAUNCH with `s = seedCate ≥ N` and `b = buyCate > 0`, start from `S` token units and `s` native zatoshis as the seeded reference pool. Compute creator allocation

```text
A = floor(S × b × F / (s × D + b × F))
T = S − A
C = s + b
```

Require `1 ≤ A < S`, `T ≥ 1`, and `C` within the bounds above. The creator receives `A`; the pool's token reserve is `T`; its required **actual locked** native reserve would be `C`. Both `s` and `b` must be funded by the creator in an enforceable settlement design. The seed has no claim or LP shares; no ADD, REMOVE, or creator withdrawal opcode exists. The initial purchase pays the same 30-basis-point input fee as later buys. This formula fixes launch pricing from the two on-wire CATE amounts and prevents an arbitrary creator-token allocation at an unrelated implied pool price. It does not itself lock `C`.

For a pool with native reserve `C > 0`, token reserve `T > 0`, BUY exact native input `q > 0` computes

```text
tokensOut = floor(T × q × F / (C × D + q × F))
C' = C + q
T' = T − tokensOut
```

Require `tokensOut > 0`, `tokensOut ≥ minTokens`, `T' ≥ 1`, and all bounds. Debit exactly `q` from the buyer's native funds **only if atomic settlement exists**; credit `tokensOut` to the buyer's indexed token account and consume the nonce only in the same accepted transition. The full `q`, including the fee portion, increases native reserve.

For SELL exact token input `x > 0`, compute

```text
cateOut = floor(C × x × F / (T × D + x × F))
T' = T + x
C' = C − cateOut
```

Require the signer owns `x` token units, `cateOut > 0`, `cateOut ≥ minCate`, `C' ≥ N`, and all bounds. Debit `x` token units; credit them to pool reserve; pay **exactly** `cateOut` native zatoshis to the signer's canonical P2PKH output; reduce actual locked native value to `C'`; and consume the nonce, all atomically or none. The native transaction fee is a separate expense of the signer, never silently subtracted from `cateOut` or the pool. No protocol administration fee is defined.

For every successful BUY or SELL, `C'×T' ≥ C×T` using arbitrary-precision multiplication. Before launch and after every trade, `S = sum(all account token balances) + T`. The actual enforceably locked native value must equal `C`; an indexer-only number does not meet that invariant.

## 4. Candidate deterministic validation order

A hypothetical settled implementation would replay confirmed blocks by height and transactions in serialized block order. It must classify *all* CATL/CAT2/CATD-looking outputs before parsing one record, then check canonical carrier, exact version/length, pinned full genesis, signer and previous P2PKH output, `SIGHASH_ALL`, activation and inclusive deadline, next shared nonce, ticker existence or collision, balances, formulas, slippage, bounds, and **native settlement proof** before mutating any token, pool, or nonce state. An accepted LAUNCH atomically claims a ticker unclaimed by CAT2 or CATL and creates the fixed supply; a later CAT2 deploy for that ticker is inert in the integrated reducer. Existing CAT2-only indexers do not recognize CATL creation.

If any check fails, no CATL state changes. The underlying chain transaction may still be valid and pay a fee or move native CATE. Mempool order has no authority. A same-block earlier valid claim or nonce use changes the state checked by a later transaction; multiple records inside one transaction have no ordering and are all inert. On a reorganization, remove disconnected transitions and replay the replacement canonical blocks. A record re-mined at another height or after different earlier transactions is checked anew.

Under the current chain, the settlement-proof check cannot pass for a keyless native pool, so the entire candidate state machine stays inactive. A `quoted` result describes formula output only, not a claim to tokens or CATE.

### Failure and cancellation lifecycle

The [architecture lifecycle](architecture-and-boundaries.md#4-cancellation-failure-and-reorganization) governs wallet and relay status. An unmined intent has no canonical CATL effect and may still be mined after a user stops broadcasting it. A mined but invalid inscription has **no token or pool state to reverse**; its valid native CATE outputs and fee remain on the canonical chain. For example, if a BUY transaction pays 10 CATE but an earlier confirmed operation used its nonce, the BUY is inert while the 10-CATE payment remains. A relay must report both facts and cannot “cancel” the payment or promise a refund. This is why a native-CATE BUY remains inactive here.

If a future, genuinely settled immediate swap is confirmed, a later cancellation record cannot undo that completed fill. A future orderbook may define a separately signed CANCEL for an **unfilled remainder only**, with fill and cancel precedence determined by confirmed transaction order; CATL version 2 defines no order or cancel opcode. A reorganization is different: discard the orphaned branch's CATL state and replay the canonical replacement, while native CATE chain effects follow the same canonical branch. Any refund outside a reorg needs a new real CATE transaction and valid token accounting; this draft promises none.

## 5. Candidate version 2 language

Keep v0.1's 74-byte direct-push, zero-value carrier `6a 4a <74 bytes>`, full 32-byte genesis at offsets 6–37, uppercase NUL-padded ticker at 38–45, u64 shared account nonce at 46–53, and inclusive u32 height deadline at 54–57. Use magic `CATL`, byte 4 **`02`**, and opcodes LAUNCH `01`, BUY `02`, SELL `03` at byte 5. All integers are unsigned big-endian; the last two fields are u64 at offsets 58–65 and 66–73. No JSON, trailing bytes, nested records, optional fields, or multiple protocol-looking outputs are allowed. One transaction containing two CATL/CAT2/CATD-looking outputs, or one pushed blob with concatenated records, is wholly inert. Unknown versions are inert. The first input's compressed P2PKH signer with `SIGHASH_ALL` is the account, as in v0.1. Wallet type is not encoded.

| Opcode | Offset 58 (`a`) | Offset 66 (`b`) | Meaning |
| --- | --- | --- | --- |
| LAUNCH | `seedCate` | `buyCate` | Creator proposes native CATE seed plus an initial exact-input CATE purchase. Version 2 replaces v0.1's `creatorTokens` field with `buyCate`; creator tokens are computed, not chosen independently. |
| BUY | `cateIn` | `minTokens` | Exact native CATE input and minimum token output. |
| SELL | `tokensIn` | `minCate` | Exact token input and minimum native CATE output. |

All four amount kinds are positive integers in their respective base units. A launch creator chooses both `seedCate` and `buyCate` in the wallet and sees the resulting token allocation and total CATE cost before signing. `seedCate` is liquidity capital with **no withdrawal right in this candidate version**; it is not part of the creator's token purchase. The seed is necessary because a constant-product pool cannot price its first buy from zero native reserve. A different seed or liquidity ownership policy requires another version. All native amounts must also fit Catecash's consensus money range; u64 encoding alone does not make an amount valid.

## 6. Reproducible vectors

The following vectors use a **synthetic all-zero genesis**, ticker `AAA`, one account with nonces 0, 1, 2, and deadlines 1000, 1001, 1002. They test encoding and arithmetic only; there is no real settlement, and the expected live status is `unsettled/inactive` with no state change. Each payload is 74 bytes, preceded by script bytes `6a4a` if placed in a transaction.

| Operation | Payload hex |
| --- | --- |
| LAUNCH `seedCate=10000000000`, `buyCate=1000000000` | `4341544c0201000000000000000000000000000000000000000000000000000000000000000041414100000000000000000000000000000003e800000002540be400000000003b9aca00` |
| BUY `cateIn=100000000`, `minTokens=34305123150144835` | `4341544c0202000000000000000000000000000000000000000000000000000000000000000041414100000000000000000000000001000003e90000000005f5e1000079e053e7572543` |
| SELL `tokensIn=100000000000000000`, `minCate=284885132` | `4341544c0203000000000000000000000000000000000000000000000000000000000000000041414100000000000000000000000002000003ea016345785d8a00000000000010fb008c` |

Conditional arithmetic from those records:

| Step | Token amount delivered | Native reserve `C` | Token reserve `T` |
| --- | ---: | ---: | ---: |
| LAUNCH | creator `380776575429662635` | `11000000000` | `3819223424570337365` |
| BUY | buyer `34305123150144835` | `11100000000` | `3784918301420192530` |
| SELL | seller `284885132` zatoshis | `10815114868` | `3884918301420192530` |

For the SELL vector, assume the signer still owns at least `100000000000000000` tokens; the launch creator does. Test rejection at `minTokens = 34305123150144836` for the BUY and `minCate = 284885133` for the SELL. Test a second valid CAT2/CATL output, a concatenated payload, stale nonce, height above deadline, an earlier same-block ticker claim, and a reorganization; each is inert with no partial state. In current Catecash **all** three valid-looking vectors remain inactive even though their formula results are shown.

## 7. Native settlement boundary

To call this historical direct native-CATE pool settled, each accepted LAUNCH would have to create an enforceably locked native balance of `s+b`; each BUY would have to add exactly `q`; each SELL would have to decrease that balance by exactly `cateOut` and put exactly that amount in the signer's spendable P2PKH output. The trade's token transition and native movement would have to either both occur or both fail. Current CATL/CAT2/CATD indexer replay cannot impose this condition on Catecash consensus. This direct-pair AMM therefore **cannot activate as a settled pool** from indexer interpretation alone. An indexer may observe a real payment output, but cannot make it conditional on token acceptance or guarantee a later payout. The selected wCATE node feature does not activate this old pair.

A consensus-enforced direct native-CATE AMM pool UTXO or covenant is **not the selected design**. The selected node work is limited conceptually to a distinct wCATE wrapper; its rules remain to be specified elsewhere. The native reserve `C` in sections 3 and 6 is a conditional calculation, not a real wallet, escrow, or chain balance.

The closest protocol-only product under existing chain rules is a **signed intent and deterministic quote index**. It can show proposed allocations, price curves, and observed native outputs with accurate `unsettled` status. It cannot promise noncustodial pooled CATE, atomic token/CATE trades, or a later seller payout. A bilateral, separately funded trade is also not automatically atomic: the native transaction may confirm while its token inscription is inert after an earlier nonce or balance change. Any product choosing that model must disclose the counterparty and failure risk rather than call it a trustless AMM.

## 8. Review and implementation limits

1. Keep native-CATE LAUNCH/BUY/SELL inactive under this architecture. Decide whether to offer an intent/quote-only product or separately design a trading model that names its actual counterparties and failure risks. Neither may be labeled a keyless settled native-CATE AMM.
2. Independently implement the candidate version 2 codec and integer formulas only as inactive parsing and quoting. Replay published byte and transaction vectors on two implementations. Audit overflow, near-empty reserves, dust and fee policy, conflicting same-block trades, multiple-record classification, ticker collision, and recovery from reorgs.
3. Wallets and independently operated relays/indexers must label quotes and settlement separately. Publish replay vectors from raw blocks and spent outputs so separate implementations reach identical interpretation decisions without relay attestations or operator approval. Maintain v0.1 parsing as inactive and preserve historical CAT2/CATD replay semantics.
4. Demonstrate that token services are optional, use bounded read-only access to existing node interfaces, and can fail or disagree without affecting node validation, mining, sync, P2P, native balances, or normal wallet use.
