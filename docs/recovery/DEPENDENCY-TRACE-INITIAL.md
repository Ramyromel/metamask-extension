# MetaMask Extension — Initial Dependency Trace

**Date checked:** 2026-12-19  
**Branch:** `recovery/metamask-v4-inventory-2026-12-19`

## 1. Extension manifest and lockfile

The current fork manifest lists these direct dependencies:

| Package               | Manifest range |          Lockfile resolution | Initial role                   |
| --------------------- | -------------: | ---------------------------: | ------------------------------ |
| `eth-chainlist`       |     `^0.0.795` |                    `0.0.795` | EVM chain metadata package     |
| `viem`                |      `^2.21.8` | to be traced at import sites | Ethereum client library        |
| `ethers`              |       `^5.7.0` | to be traced at import sites | Ethereum client library        |
| `@viem/anvil`         |      `^0.0.10` |                     `0.0.10` | Anvil process/test tooling     |
| `@metamask/foundryup` |       `^1.0.1` |                      `1.0.1` | MetaMask Foundry installer CLI |

The lockfile records `eth-chainlist` as a package with no runtime dependencies. It records `@metamask/foundryup` with a `mm-foundryup` binary and `@viem/anvil` with process/network helper dependencies.

## 2. Important distinction: `eth-chainlist` is not `@ethereum-lists/chains`

The `Ramyromel/chains` snapshot repository identifies itself as package `@ethereum-lists/chains` and exports files from `_data/chains`.

The Extension, however, directly depends on package `eth-chainlist`. Its npm package metadata identifies a different source repository, `poowf/eth-chainlist`, and describes it as an EVM chain list based on Chainlist.org data.

Therefore:

- **VERIFIED:** the Extension depends on `eth-chainlist@0.0.795`.
- **VERIFIED:** the forked `chains` repository is `@ethereum-lists/chains`.
- **VERIFIED:** these are different package names and the npm metadata points to different source repositories.
- **NOT VERIFIED:** the Extension's `eth-chainlist` dependency consumes the user's `Ramyromel/chains` fork.
- **NOT VERIFIED:** changing `Ramyromel/chains` would change the Extension's current runtime chain data.

Do not treat the existence of the `chains` fork as proof that the Extension uses it. The next step is to trace actual imports and the upstream data lineage.

## 3. Foundry and Anvil relationship

The Extension manifest directly lists `@metamask/foundryup` and `@viem/anvil`. This is concrete evidence that Foundry/Anvil-related developer tooling is part of the Extension's dependency graph.

It does **not** prove that the `Ramyromel/foundry` fork supplies the code used by the Extension. The next step is to trace the installed CLI's scripts, binary download targets, and the Extension's build/test scripts.

## 4. Wagmi relationship

The inspected `Ramyromel/wagmi` snapshot manifest lists `viem` and `@viem/anvil` as development dependencies. The Extension manifest lists `viem` and `@viem/anvil` directly but does not list `wagmi`.

This supports a shared Ethereum tooling ecosystem, not a direct Extension-to-Wagmi package dependency.

## 5. Next verification actions

1. Locate all Extension imports of `eth-chainlist`, `viem`, `ethers`, and `@viem/anvil`.
2. Inspect the exact `eth-chainlist@0.0.795` package contents and determine its data update/source process.
3. Inspect `@metamask/foundryup@1.0.1` source and the binary/version selection logic used by the Extension.
4. Compare the Extension's actual chain metadata flow with `@ethereum-lists/chains` before proposing any integration.
