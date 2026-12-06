# CATE Launchpad

Review drafts for a wallet-agnostic CATE-20 token launch language on Catecash.

- [CATL inscription language v0.1](docs/cate20-launchpad-language-v0.1.md) is a design draft. CATL has no activation height on any network, and no LAUNCH, BUY, or SELL record changes launchpad state under this draft.
- Trustless settlement of native CATE for the pool remains unresolved. The specification keeps every operation inactive until that requirement and deterministic pricing rules are solved and reviewed.
- Token creation is intended for wallets (iOS and future Chrome extension); the relay/indexer would verify confirmed records. No separate launchpad application or service is required.

Related specifications: [CATE-20 transparent token protocol](https://github.com/catecash/catecash-token/blob/main/SPEC.md) and [CATE-20 DEX draft](https://github.com/catecash/catecash-dex/blob/main/SPEC.md). The existing DEX draft covers two CATE-20 tokens, not native CATE.
