# Contract verification notes

## Status vocabulary

The source repository uses several different kinds of status. They are not interchangeable.

| Label | Meaning in these docs |
| --- | --- |
| Verified | The deployment record explicitly labels the deployment or upgrade as verified. |
| Source verification not requested | The record explicitly says source verification was not requested. |
| On-chain configuration checked | The record says code is present and/or configuration checks passed, without claiming explorer source verification. |
| Deployed/configured/live | The record describes deployment and operational configuration but does not provide an explicit source-verification field. |
| Unknown / not stated | The available record does not make a verification claim. |
| Retired | The record says the contract is retired or paused for the relevant use. |

## Explicit repository evidence

- `contract/keys-v2-mainnet-deployment.json` uses `activated-live-verified`.
- `contract/greentown-rps-mainnet-deployment.json` uses `upgraded-locked-reveal-verified`.
- `contract/greentown-ludo-mainnet-deployment.json` uses `deployed-verified`.
- `contract/green-upgradeable-suite-production-mainnet-deployment.json` uses `deployed-configured-paused-verified` and includes verification checks such as matching owners, copied markets, bound collaborators, and a verified linked executor.
- `contract/gnft-production-mainnet-deployment.json` reports `deployed-configured-and-live`, confirms code presence and on-chain configuration checks, and explicitly sets `sourceVerification` to `not-requested`.
- `contract/green-stack-v3-production-mainnet-deployment.json`, `contract/green-launcher-production-mainnet-deployment.json`, `contract/green-pair-trade-router-production-mainnet-deployment.json`, and `contract/green-pair-kyber-router-production-mainnet-deployment.json` report deployed/configured/live state, but the reviewed top-level records do not state explorer source verification.
- `contract/raffle-manager-mainnet-deployment.json`, `contract/tip-router-mainnet-deployment.json`, `contract/green-vault-mainnet-deployment.json`, and `contract/wallet-migration-erc721-batcher-mainnet-deployment.json` contain deployment data without an explicit verification status in the reviewed record.

## What “verified” does not mean

The word `verified` in a repository deployment record is not a security audit, economic audit, or guarantee that a contract is risk-free. It also does not prove that every related token, external venue, frontend action, or historical contract has the same status.

When a row says “source verification not stated,” that is deliberate. No stronger claim should be inferred from a successful deployment, bytecode hash, runtime-code check, or a live status label.

## Update procedure

When refreshing these docs, preserve the distinction between:

1. the address recorded in a source deployment artifact;
2. the contract's current on-chain code and configuration;
3. explorer source verification;
4. operational state such as live, paused, retired, or superseded.

Only update a verification label when the new source record or a separately documented live check supports it.
