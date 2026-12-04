# GreenTown technology

This is a source-based technology inventory. Versions are included where they were present in package manifests; unlisted versions should not be inferred.

## Application technologies

| Area | Observed technologies | Evidence in GreenTown |
| --- | --- | --- |
| Web application | Next.js, React, TypeScript, Tailwind CSS, SWR | `migratedFrontend/package.json`, frontend source and tests |
| Authentication and wallets | Privy React auth, Coinbase CDP, Coinbase embedded-wallet flows, `jose`, Web3 tooling | `migratedFrontend/package.json`, wallet/auth source and tests |
| Backend API | Node.js, Express, PostgreSQL client, Redis client, Zod validation, rate limiting, Helmet, CORS | `backend/package.json` |
| Blockchain access | `ethers` 6.x in backend/indexer/contracts, `web3` in the web app | package manifests and contract scripts |
| Indexing and chain processing | Node.js, `ethers`, PostgreSQL, event/RPC processing, market and transfer indexers | `indexer/package.json`, `indexer/src`, `indexer/test` |
| Realtime and notifications | Socket.IO, Redis adapter/emitter, PostgreSQL, JWT/JWE helpers | `wss/package.json`, `wss/src` |
| Media and uploads | Sharp, Multer, S3 SDK packages, web push | `backend/package.json` and backend tests |
| Landing experience | Next.js and React | `Gcat/package.json` |

## Smart-contract technologies

The contract workspace uses:

- Solidity contracts compiled and tested with Hardhat;
- OpenZeppelin Contracts and Contracts Upgradeable;
- Ethers.js 6 for deployment and interaction scripts;
- Uniswap v4 core/periphery integrations;
- Solmate utilities;
- JavaScript Hardhat tests covering launchpad, trading, NFT, game, raffle, vault, tips, and wallet-migration behavior.

The contract package also contains upgradeable patterns, ERC-721/ERC-20 integrations, signed-order flows, bonding-curve launch flows, Uniswap v4 hooks and lockers, NFT marketplaces, airdrop vaults, and game escrow contracts. This list describes code capabilities; it does not assert that every historical implementation remains active.

## Public-facing code areas

These folders are useful when connecting the docs to the source repository:

- `migratedFrontend/` — user-facing GreenTown web experience;
- `backend/` — API routes, auth-related logic, game/social/trading features, and background workers;
- `indexer/` — blockchain events, markets, launches, NFTs, points, raffles, and activity projections;
- `wss/` — realtime events and Socket.IO-related code;
- `contract/` — Solidity contracts, Hardhat tests, deployment records, and contract interaction scripts;
- `Gcat/` — Ghost Cats/Gcat landing experience and assets.

## Version notes

The inspected manifests identify Next.js `16.2.12`, React `18.2.0` in the migrated frontend, TypeScript `5.9.3`, Node service packages, Hardhat `2.22.0`, OpenZeppelin `4.9.6`, and Ethers.js `6.17.0`. Dependency versions may change in the source repository; treat the source manifests as authoritative for updates.
