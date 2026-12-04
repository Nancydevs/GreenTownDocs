# GreenTown features

These capabilities are derived from GreenTown source folders, test names, contract names, and deployment records. A feature listed here means the repository contains implementation or test evidence; it is not a promise that every feature is enabled for every user at every moment.

## Community and identity

- Wallet and social authentication flows, including Privy and Coinbase CDP integrations.
- User profiles, GreenTown usernames, wallet identity, invite links, and session recovery paths.
- Posts, replies, quotes, reactions, stories, community activity, and feed caching.
- Direct chat, message translation, cached post translation, push notifications, and activity feeds.
- Town Hall/community verification, points, seasons, leaderboards, and user activity views.

## Token launches and markets

- GreenTown launchpad and Green Launcher flows for creating and trading community tokens.
- Bonding-curve trading before graduation, followed by liquidity and market flows using Uniswap v4-related contracts.
- Native and paired launch lanes, airdrop vaults, migration/locker contracts, launch routers, trade routers, and market indexing.
- Quote-token markets for assets recorded in the production launch configuration, including NVDA, TSLA, AAPL, META, MSFT, SPCX, CASHCAT, and STONKBROKER.
- GreenTown routing for supported markets, with market snapshots, spot prices, volume, liquidity-related data, external-token admission, and venue policies.
- Kyber and Uniswap-related routing paths, including legacy and current router records.
- Key-based rewards and staking-related flows, including V2 keys, reward routes, adapters, and fee distribution records.
- Hyperliquid-related perpetuals functionality represented by backend routes, order, position, points, funding, and reconciliation tests.

## NFTs and collectibles

- GNFT collection creation, collection metadata, asset registration, minting, free-mint allocation, key gating, and fee policies.
- GNFT marketplace buying/listing flows, creator-selected mint pricing, external ERC-721 collection admission, and optional ERC-2981 royalty handling.
- Collection supply configuration and marketplace royalty caps represented in GNFT upgrade records.
- OpenSea-related indexing and listings, external NFT metadata, gallery sorting, and wallet migration support.
- Ghost Cats/Gcat landing and collectible experiences.

## Games and interactive mechanics

- GreenTown RPS with wager settlement, authorized-signature gating, minimum wager controls, atomic settlement, and locked-reveal upgrades.
- GreenTown Ludo escrow with treasury and settlement behavior.
- Chess and other game workers represented in backend tests and game-related source.
- Coin Flip, Mines, raffles, Halloween Hunt, and game-related reward/revenue flows represented in backend/indexer code and tests.
- Raffle manager contract and raffle draw/indexing behavior.

## Wallets, transfers, and safety controls

- Embedded and externally connected wallet flows, wallet balance checks, wallet attribution, and wallet migration.
- ERC-721 wallet-migration batching contract support.
- Contract pause/unpause controls, authorized signer checks, stale-price protection, route admission policies, and replay/idempotency tests.
- Rate limiting, input validation, response privacy, and security-header code in the backend.

## Product status language

The source repository contains both production records and work-in-progress/roadmap notes. `FEATURES.md` intentionally describes the feature surface without labeling every feature as live. For production contract state and verification wording, use [CONTRACTS.md](./CONTRACTS.md) and [VERIFICATION.md](./VERIFICATION.md).
