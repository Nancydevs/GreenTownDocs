# GreenTown Documentation

GreenTown is a social and on-chain creator platform built around community identity, token launches, trading, NFTs, games, and rewards. The source repository is the `GreenTown` project in the parent workspace; this repository is a lightweight public documentation companion.

The docs are intentionally focused on product features, technology, and public contract addresses. They are not a copy of the application source code.

## Documentation map

| Document | What it covers |
| --- | --- |
| [TECHNOLOGY.md](./TECHNOLOGY.md) | Technologies and major code areas observed in GreenTown. |
| [FEATURES.md](./FEATURES.md) | Product capabilities represented by the application, indexer, tests, and contract records. |
| [CONTRACTS.md](./CONTRACTS.md) | Public contract addresses (CA), network, role, and deployment-record status. |
| [VERIFICATION.md](./VERIFICATION.md) | How verification labels were interpreted and where the source records are explicit or silent. |

## How to use these docs

Start with `TECHNOLOGY.md` for the technology inventory, then read `FEATURES.md` for the user-facing product surface. Use `CONTRACTS.md` when you need a public contract address. Read `VERIFICATION.md` before treating a status as source verification: the docs distinguish a deployment record that says `verified` from a record that only proves deployment or on-chain configuration.

## Network

The production contract records reviewed for this documentation identify Robinhood Chain mainnet with chain ID `4663`. Public explorer links use [Robinhood Chain Blockscout](https://robinhoodchain.blockscout.com/).

## Scope and safety

This repository contains Markdown files only. It intentionally excludes:

- private keys, seed phrases, credentials, and signing material;
- local configuration files, environment values, tokens, cookies, and secret configuration;
- hosting, deployment, infrastructure, or operational architecture;
- private user data, internal ledgers, and local research artifacts.

Contract addresses and transaction references are public identifiers, not credentials. The status statements in these docs are based on the GreenTown repository records reviewed on 2026-12-04; they are not an independent audit or a live-chain verification report.
