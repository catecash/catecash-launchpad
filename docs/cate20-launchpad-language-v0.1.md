# CATE-20 launchpad inscription language v0.1

**Status:** review draft, 2026-12-06. This document specifies a wallet-agnostic candidate language, **not an activated protocol**. No CATL record is valid for a launchpad state transition on devnet, testnet, or mainnet under v0.1. In particular, a wallet must not present a CATL buy or sell as settled. Token creation is intended to be offered by wallets, including the iOS wallet and future Chrome extension, using the same bytes and verification rules; the relay/indexer reads and validates the confirmed records. The language does not require a separate launchpad application or service.

## 1. Scope and boundary

CATL is an application-level interpretation of confirmed Catecash transactions. Chain consensus validates the transaction, its transparent inputs and outputs, and their signatures. It does not execute CATL, create CATE-20 balances, or escrow native CATE. A conforming indexer replays the canonical chain and may report a CATL record as *well formed*, but records in this draft are **inactive** and change no launchpad state. Inclusion and payment of a network fee do not imply application acceptance.

Native CATE is represented by actual transaction inputs and outputs. An OP_RETURN payload cannot itself transfer, lock, or later release it. A trustless CATE/token pool needs a specified, enforceable way to hold native CATE and pay it to an arbitrary valid seller without an operator key. No such construction is established by current CAT2/CATD rules. Section 10 is a required resolution before activating any operation.

## 2. Identity, units, and activation

The chain identity is the full 32-byte genesis block hash in display-byte order (the bytes obtained by decoding the canonical 64-character lowercase RPC hex string). Comparisons are exact. No network names, address prefixes, wallet type, or server endpoint enter the record. The indexer must pin the expected genesis and refuse a mismatched node. A future release must assign a distinct protocol version and publish, for each genesis, an activation height and immutable economic and native-output rules before accepting records. This v0.1 assigns **no activation height**. Unknown versions and records before activation are inert.

A ticker is 1–8 ASCII `A`–`Z` bytes followed by NULs to eight bytes. It has no name, logo, or metadata. Its intended CATL token has 42,000,000,000 display units, eight decimals, and exactly 4,200,000,000,000,000,000 base units. No amount, decimals, mint, metadata, or later supply change can be selected in the language. All token amounts are base units; all native CATE amounts are zatoshis. Arithmetic uses unsigned arbitrary-precision intermediates; serialized amounts and resulting account or reserve quantities must fit u64 (`0` through `2^64−1`).

## 3. Canonical carrier and envelope

One CATL record occupies one **zero-value** transparent `OP_RETURN` output whose script is exactly `6a 4a <74 payload bytes>`: `OP_RETURN`, one direct push of 74 bytes, and no trailing opcode or data. `PUSHDATA1`, nonzero output value, truncation, and extra bytes are noncanonical. This carrier is within the existing writer's 80-byte data limit and the direct-push limit of 75 bytes.

**One transaction, one record; no batch mode.** For classification, a *protocol-looking output* is any zero-value `OP_RETURN` whose first pushed data bytes begin with `CATL`, `CAT2`, or `CATD`, even if its remaining payload, push form, or script tail is malformed. A future integrated parser must inspect every output before applying state. If a transaction has two or more protocol-looking outputs, the **whole transaction is inert for CATL, CAT2, and CATD**. If one pushed blob contains concatenated records, an apparent nested/container format, or any bytes beyond the single record's exact length, reject the whole blob; never scan for an inner or later valid record. The same holds for trailing script bytes after a pushed record. No partial operation or nonce change is permitted. A sole malformed lookalike is inert and claims no ticker. This rule makes the signed transaction have one unambiguous state transition and prevents independent parsers choosing different records. Future batching requires a new version with explicit count, per-item lengths, ordering, and all-or-nothing atomicity rules.

This is a **prospective CATL activation rule**, not a retroactive rewrite of existing CAT2/CATD chain history. The current `src/indexer.mjs` counts only outputs that fully decode as CAT2 or CATD; it ignores malformed protocol-looking outputs when deciding whether a separate valid record applies. The existing CATD draft likewise describes counting syntactically valid records. Before activation, an integrated reducer must specify the exact activation boundary and preserve replay of pre-activation CAT2/CATD records while enforcing the stricter classification on and after that boundary.

All multibyte integers use unsigned big-endian encoding. Every operation is exactly 74 payload bytes:

| Offset | Size | Field | Rule |
| ---: | ---: | --- | --- |
| 0 | 4 | magic | ASCII `CATL` (`43 41 54 4c`) |
| 4 | 1 | version | `01` |
| 5 | 1 | opcode | LAUNCH `01`, BUY `02`, SELL `03` |
| 6 | 32 | genesis | full network genesis hash |
| 38 | 8 | ticker | uppercase ASCII, NUL padded |
| 46 | 8 | nonce | account's next shared CATE-20 nonce, u64 |
| 54 | 4 | deadline | inclusive block height, u32 |
| 58 | 8 | amount in | LAUNCH/BUY: native CATE zatoshis; SELL: token base units, u64, positive |
| 66 | 8 | bound | LAUNCH: creator's requested token base units; BUY: minimum token base units; SELL: minimum native CATE zatoshis, u64, positive |

There are no optional fields, alternate encodings, text JSON payloads, or implicit defaults. Decimal human-readable quantities must be converted exactly to integers before encoding. A parser must reject an unknown opcode, version, wrong length, bad ticker or padding, zero amount or bound, or noncanonical carrier. The first 58 bytes are the common envelope; offsets 58–73 are operation-specific. The LAUNCH amount and bound express the creator's intended initial CATE purchase and token allocation; they do **not** determine a price or move CATE by themselves.

Human-readable diagnostic form (never a wire format): `CATL/1 LAUNCH <genesis> <TICK> n=<u64> until=<u32> cateIn=<u64> creatorTokens=<u64>`; `BUY ... cateIn=<u64> minTokens=<u64>`; `SELL ... tokensIn=<u64> minCate=<u64>`. Wallets may show display units, but must also be able to reproduce the exact integers and payload bytes.

## 4. Transaction and signer requirements

The first transparent input must spend a confirmed or subsequently confirmed P2PKH previous output. Its `scriptSig` must consist of one canonical direct push of a valid DER ECDSA signature plus exactly `SIGHASH_ALL` byte `01`, followed by one direct push of a 33-byte compressed secp256k1 public key (`02` or `03` prefix), with no other script bytes. The previous output must be the canonical P2PKH script for `HASH160(pubkey)`. The chain must validate that signature for this transaction; an indexer must verify or rely on a verified block plus the exact previous output, not merely trust a claimed address in a record. The account ID is the lowercase 20-byte HASH160 hex. `SIGHASH_ALL` commits all transaction outputs, including CATL. Inputs after the first do not authorize a different CATL account.

Other transparent outputs may pay fees or change under chain rules. There is currently **no valid native CATE pool output template** for LAUNCH or BUY, and no enforceable spend path for SELL. A payment to a conventional P2PKH address, an operator address, or an unspendable script does not meet the trustless settlement requirement. A later activated version must specify exact output indices/scripts/amounts, how an indexer checks net native movement, and the spend authorization and atomicity for a SELL. Shielded flows cannot substitute for an unspecified transparent settlement proof.

## 5. Ordering, nonce, deadline, and ticker claim

Process only confirmed blocks in height order and transactions in **their serialized order within each block**. That order is canonical for application replay. After the first accepted transaction changes a ticker claim, account nonce, or pool state, every later transaction in the same block is checked against that new state; a conflicting later operation becomes inert. Transaction order does **not** define an order among several inscriptions inside one transaction or one blob: section 3 rejects that transaction as a whole, with no first-record-wins rule. A transaction has at most one candidate state transition. The account nonce is shared with CAT2 transfers and CATD operations, starts at zero, and advances by one only after an accepted operation. A nonce mismatch or u64 overflow is inert. LAUNCH also uses and, if accepted, consumes the creator's nonce. The block height must be at most `deadline`, and a future activated protocol must also require height at least its published activation height. A deadline cannot be extended after signing; mempool arrival has no precedence.

LAUNCH is the **creation operation** for a CATL token; it does not follow, depend on, or convert a CAT2 standard deployment. At the position of an accepted LAUNCH, the ticker must be free of every earlier accepted CAT2 deployment and CATL launch, comparing ASCII case-insensitively with historical CAT2 names. LAUNCH then atomically claims that ticker and creates the fixed-supply token and initial allocation described in section 6. Afterward, a CAT2 deployment or another CATL LAUNCH for the same ticker must be inert. The first *accepted* claim in chain order wins. A well-formed but inactive, invalid, or reorged-out record claims nothing. This bidirectional collision rule requires one integrated CAT2/CATL reducer at activation; existing CAT2-only indexers will not recognize CATL creation and must be upgraded before anyone can rely on CATL ticker or balance state.

## 6. Intended state machine and invariants

State consists of `tokens[ticker]`, `accounts[hash160].balances[ticker]`, `nonces[hash160]`, and `pools[ticker]`. A CATL pool is accounting state, never a P2PKH wallet or private key. For every activated token, `issued = sum(account token balances) + pool token reserve = 4,200,000,000,000,000,000`. No mint or burn operation exists. All values stay nonnegative and within u64. Failed checks change **none** of these fields.

The intended atomic transitions, which are **specified as requirements but disabled in v0.1**, are:

| Operation | Preconditions in addition to sections 2–5 | Atomic token-state effect after native settlement is proved |
| --- | --- | --- |
| LAUNCH | ticker unclaimed by CAT2 or CATL; `0 < creatorTokens < issued`; native creator payment proved; future published price and initial reserve rules satisfied | atomically claim ticker and create the fixed-supply token; credit creator `creatorTokens`; reserve `issued − creatorTokens` token units in its pool; initialize native reserve from the proved CATE payment under the future economic rule; consume nonce |
| BUY | token and pool exist; proved native payment; future deterministic price yields token output at least `minTokens` and no more than token reserve | decrease token reserve; credit buyer; increase native reserve by the exact native deposit; consume nonce |
| SELL | token and pool exist; seller owns `tokensIn`; future deterministic price yields native output at least `minCate`; native payout is enforceably made in the same authorized transaction | debit seller tokens; increase token reserve; decrease native reserve by exact native payout; consume nonce |

The creator chooses an initial CATE spend; the remaining token supply is assigned to pool accounting at launch. This draft deliberately does not invent the launch price, curve, swap fee, rounding, minimum liquidity, or native reserve seed. Without those rules, the table cannot be executed. A future version must define them with integer formulas, all bounds and rounding points, and byte-level examples. Native reserve accounting must equal independently verifiable locked native value after every accepted transition; an indexer's number alone is insufficient.

## 7. Failure, status, and reorganization

The wire language has no error response field. An indexer should expose `malformed` (noncanonical bytes), `unauthorized` (first-input or signature failure), `wrong-network`, `inactive`, `expired`, `nonce-mismatch`, `ticker-taken`, `insufficient-token`, `unsettled-native`, `economic-rule-unavailable`, `accepted`, and `reorged` as **diagnostic API statuses**, not consensus codes. When multiple reasons apply, `malformed`, `unauthorized`, `wrong-network`, `inactive`, then semantic checks are a recommended display priority; acceptance is determined by the full validation conjunction. Under v0.1 every otherwise eligible CATL record is `inactive`; it never consumes a nonce or claims a ticker. A chain fee may still be paid.

On a reorganization, discard transitions from disconnected blocks and replay replacement blocks from the last common ancestor in their order. A previously displayed `accepted` or `inactive` decision may become `reorged` and then receive a new decision if re-mined. Wallets must show confirmation depth and the pinned genesis and must not treat mempool order as final. Replay from the same start state and canonical chain must yield identical state and statuses.

## 8. Byte examples and conformance vectors

These examples use genesis `00` repeated 32 times as a **synthetic test chain identity**. The signer and transaction are omitted, so the payloads test encoding only and can never be accepted on a real chain. Each payload is 74 bytes; its exact script is `6a4a` followed by the hex below. Amounts are base units, not display strings.

| Form | Exact payload hex | Expected decode / status |
| --- | --- | --- |
| `LAUNCH AAA n=0 until=100 cateIn=1000 creatorTokens=100000000` | `4341544c0101` + `00`×32 + `4141410000000000` + `0000000000000000` + `00000064` + `00000000000003e8` + `0000000005f5e100` | canonical LAUNCH; inactive |
| `BUY AAA n=1 until=101 cateIn=50 minTokens=2` | `4341544c0102` + `00`×32 + `4141410000000000` + `0000000000000001` + `00000065` + `0000000000000032` + `0000000000000002` | canonical BUY; inactive |
| `SELL AAA n=2 until=102 tokensIn=3 minCate=1` | `4341544c0103` + `00`×32 + `4141410000000000` + `0000000000000002` + `00000066` + `0000000000000003` + `0000000000000001` | canonical SELL; inactive |

The `+` and `×` notation in this table instructs byte concatenation/repetition, not literal payload characters. Reject the same bytes with `6a4c4a` (PUSHDATA1), a 73-byte payload, lowercase `aaa`, a nonzero byte after ticker NUL, or an all-zero amount. A matching record with no first-input signer is `unauthorized`; a matching record on a nonzero genesis is `wrong-network`; after a future activation, a deadline of 100 at height 101 is `expired`. None changes state.

Additional **whole-transaction rejection vectors** for the prospective classification rule (`D = 4341543203014141410000000000`, a canonical 14-byte CAT2 v3 `AAA` deploy payload; `L` is the 74-byte LAUNCH payload in the first row above):

| Output scripts in one transaction | Expected result |
| --- | --- |
| `6a1c` + `D` + `D` (one 28-byte pushed blob) | no inner CAT2 deploy; no state or nonce change |
| `6a4b` + `L` + `00` (one 75-byte pushed blob) | trailing byte rejects CATL; no state change |
| `6a4a` + `L` + `00` (trailing script opcode) | noncanonical script rejects CATL; no state change |
| `6a0e` + `D`, and `6a04 4341544c` in a second output | two protocol-looking outputs: reject both, even though the CATL-looking output is malformed; no CAT2 deploy |
| `6a0e` + `D`, and `6a4a` + `L` in a second output | two valid protocol records: reject both; no ticker claim or nonce change |

**Ordering vectors for a future activated version** (these are state-machine scenarios, not claims that v0.1 accepts operations):

| Canonical chain scenario | Expected result |
| --- | --- |
| One block serializes valid LAUNCH `txA` for `AAA` before otherwise valid LAUNCH `txB` for `AAA` | `txA` claims `AAA`; `txB` is `ticker-taken`. Reversing their block order reverses the winner. |
| One block serializes an accepted CAT2 deploy for `AAA` before otherwise valid CATL LAUNCH for `AAA`, or the reverse | The earlier accepted creation claims `AAA`; the later creation is `ticker-taken` in the integrated reducer. |
| One block serializes two otherwise valid operations by the same signer, both nonce `7`, as `txA` then `txB` | `txA` consumes nonce `7`; `txB` is `nonce-mismatch`. Reversing order reverses the winner, assuming independent balance and pool checks pass. |
| A block containing accepted `txA` is disconnected; its replacement contains `txB` claiming the same ticker or nonce | Roll back `txA` and replay the replacement: `txB` may be accepted, and `txA` no longer owns the claim. If `txA` later reappears, validate it anew at its new position. |

## 9. Acceptance criteria for a future activated version

1. Publish the exact genesis hashes, activation heights, version number, and immutable byte layout; maintain identical behavior in iOS and browser wallets and two independent indexers.
2. Define and demonstrate keyless native CATE lock and arbitrary valid seller payout with transaction-level atomicity. Prove the native reserve from canonical UTXOs, including fees, change, partial payments, double spends, and reorgs. If existing chain rules cannot support this, keep BUY and SELL inactive and revise the product design explicitly.
3. Publish deterministic integer price, fee, rounding, slippage, and pool initialization formulas with overflow boundaries; supply actual transaction hex, expected acceptance/status, balances, reserves, and state roots for every opcode and failure path.
4. Integrate CAT2, CATD, and CATL classification, ticker collision, and shared nonce into one ordered replay. Test two claims in one block, conflicting records in one transaction, expired and duplicate nonce records, insufficient balances, and a block replacement.
5. Reconcile total token supply after every transition and reconcile the native reserve to enforceably locked chain value. Run the same vectors in independent implementations before enabling any network.

## 10. Requirements-to-implementation gap

| Requirement | Existing behavior | Gap |
| --- | --- | --- |
| Fixed v3 supply and ticker | `src/carrier.mjs` and `src/chain-reducer.mjs` encode a 14-byte CAT2 deploy; supply is 4.2×10^18 base units and all is credited to the signer. | CATL LAUNCH must itself create and claim a free ticker with its own allocation; it must not be reinterpreted as CAT2 deploy. A collision-aware unified reducer does not exist. Existing CAT2-only indexers will not see CATL creation until upgraded. |
| First-input authorization and record classification | `src/carrier.mjs` extracts compressed P2PKH first-input owner with `SIGHASH_ALL`; `src/indexer.mjs` uses verbose block previous outputs and counts only fully decoded CAT2/CATD candidates. | Reuse needs chain-validated signature assumptions and prospective protocol-looking-output rejection. Today a valid CAT2/CATD record beside a malformed lookalike can still apply. No CATL parser or writer exists. |
| Nonce and expiry | CAT2 transfers and CATD operations use shared `state.nonces`; CATD has a u32 height deadline. | CATL launch/buy/sell are absent; CAT2 deploy currently does not consume a nonce. |
| Pools | `src/dex.mjs` and `source/catecash-dex/SPEC.md` define a draft CATD constant-product pool for **two v3 CATE-20 tokens only**. DEX activation defaults to disabled. | Native CATE has no CATD asset balance, pool UTXO, payout script, or native reserve proof. CATD formulas cannot simply be applied to CATE. |
| Network and order | Indexer pins genesis, replays ordered blocks, and rolls back on reorg. | CATL full-genesis envelope, activation registry, statuses, and integrated collision rules are not implemented. |
| Wallet portability | Existing token writer is separate from iOS/browser clients. | Both wallet types need the same canonical codec and independent verification vectors before launch. |

**Open design decision:** specify an enforceable, keyless native CATE settlement mechanism under Catecash transaction rules, or change the economic model. Until then, this draft activates no LAUNCH, BUY, or SELL state transition.
