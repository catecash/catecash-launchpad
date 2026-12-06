# CATE Launchpad

Review drafts for a wallet-agnostic CATE-20 token launch language on Catecash.

- [Architecture and boundaries](docs/architecture-and-boundaries.md) sets the one-way dependency and the cancellation/failure lifecycle: Catecash nodes validate ordinary chain transactions; optional independent token relays/indexers read confirmed data and interpret inscriptions. An inert inscription does not reverse an actual CATE payment. Nodes never require token services or change consensus, mining, P2P, storage, native balances, or configuration for this project.
- [CATL economics and settlement v0.2](docs/cate20-launchpad-economics-and-settlement-v0.2.md) defines a candidate version 2 wire layout, seeded constant-product pricing, integer vectors, and the exact native CATE settlement condition. Current Catecash inscriptions cannot enforce a keyless native pool or atomic seller payout, so v0.2 is inactive.
- [CATL inscription language v0.1](docs/cate20-launchpad-language-v0.1.md) is the earlier, unchanged design draft. Its version 1 LAUNCH fields have different semantics. Neither draft assigns an activation height or changes launchpad state on any network.
- Token creation is intended for wallets (iOS and future Chrome extension). Anyone may run a relay/indexer to verify confirmed records by deterministic replay of public chain data; no relay approval is required. No separate launchpad application or service is required.

Related specifications: [CATE-20 transparent token protocol](https://github.com/catecash/catecash-token/blob/main/SPEC.md) and [CATE-20 DEX draft](https://github.com/catecash/catecash-dex/blob/main/SPEC.md). The existing DEX draft covers two CATE-20 tokens, not native CATE.
