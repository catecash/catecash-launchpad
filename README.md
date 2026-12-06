# CATE Launchpad

Review drafts for a wallet-agnostic CATE-20 token launch language on Catecash. The selected conceptual route is **CATE-20 token ↔ node-valid wCATE ↔ native CATE gas**. The first leg is interpreted by independent token relays; the second requires a future node-validated WRAP/UNWRAP feature. They are separate validation domains and are not yet one atomic end-to-end transaction. Nothing is active.

- [Architecture and boundaries](docs/architecture-and-boundaries.md) defines the separate node and token-relay responsibilities and the cancellation/failure lifecycle. Ordinary CATE-20 validity never feeds into node consensus.
- [Node-validated wCATE direction](docs/wcate-node-wrapper-direction.md) describes the selected distinct wrapper feature, the two-stage conversion route, and unresolved cross-layer atomicity.
- [wCATE node change plan](docs/wcate-node-change-plan.md) maps the proposed consensus, state, wallet, RPC, testing, and rollout work. It is planning only.
- The [Catecash node-side consensus plan](https://github.com/catecash/zebra/blob/main/docs/catecash/wcate-node-consensus-plan.md) tracks the proposed node work in the node repository. No wrapper support is live.
- [CATL economics and settlement v0.2](docs/cate20-launchpad-economics-and-settlement-v0.2.md) is an inactive historical review draft for a direct native CATE/token pair. Its candidate version 2 bytes are **not** wCATE records.
- [CATL inscription language v0.1](docs/cate20-launchpad-language-v0.1.md) is the earlier, unchanged and inactive native-pair draft. Neither versioned draft assigns an activation height or changes launchpad state on any network.
- Token creation is intended for wallets (iOS and future Chrome extension). Anyone may run a relay/indexer to verify confirmed records by deterministic replay of public chain data; no relay approval is required. No separate launchpad application or service is required.

Related specifications: [CATE-20 transparent token protocol](https://github.com/catecash/catecash-token/blob/main/SPEC.md) and [CATE-20 DEX draft](https://github.com/catecash/catecash-dex/blob/main/SPEC.md). Fixed-supply CAT2 v3 and the two-v3-asset CATD draft cannot treat distinct node-valid wCATE as a normal CATE-20 token without an explicit future integration design.
