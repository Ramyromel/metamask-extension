# Dependency Trace — Foundry, Anvil, Wagmi, and BSC

Date: 2026-12-19
Target recovery branch: `recovery/metamask-v4-inventory-2026-12-19`

## Scope

This note traces the roles of the dependencies and repository history relevant to restoring the MetaMask Extension development environment. It does not change application code, dependencies, lockfiles, or workflows.

## 1. MetaMask Extension: Foundry / Anvil

### VERIFIED — project-level configuration

The inspected Extension `package.json` on the recovery branch declares:

- `@metamask/foundryup` as a development dependency (`^1.0.1`).
- `@viem/anvil` as a development dependency (`^0.0.10`).
- `anvil` script: `node_modules/.bin/anvil`.
- `foundryup` script: `yarn mm-foundryup`.
- `dapp-chain` script starts Anvil and then the test DApp.
- `postinstall` invokes `yarn foundryup` as part of local setup (unless the CI short-circuit applies).

The same manifest has a `foundryup` configuration with exactly one binary: `anvil`, plus SHA-256 checksums for Darwin amd64/arm64, Linux amd64/arm64, and Windows amd64. It does not configure `forge`, `cast`, or `chisel` in this Extension manifest.

### VERIFIED — dependency roles

- `@viem/anvil@0.0.10` is described by its package documentation as a TypeScript wrapper for Foundry Anvil. Its documentation explicitly says Anvil must be installed separately.
- `@metamask/foundryup@1.0.1` exposes the `mm-foundryup` CLI. Its package documentation says it installs Foundry binaries, with the default behavior selecting the latest Foundry version.
- Consequently, `@viem/anvil` is not the Anvil executable. The Extension's configured binary installation is centered on `@metamask/foundryup` and the manifest's checksums.

### DERIVED — recovery implication

The Extension's direct Foundry integration is a developer/test-environment integration, with Anvil specifically configured as the local JSON-RPC test node. This is not evidence that the fork `Ramyromel/foundry` provides the installed binary or that the Extension consumes code from that fork.

### OPEN GAP

The exact published source archive and resolved transitive package contents for `@metamask/foundryup@1.0.1` have not yet been compared with any source in `Ramyromel/foundry`. The package's upstream source provenance and the exact binary release selected by its default installer remain to be verified. Do not substitute the fork's binary or change the installer based on repository naming alone.

## 2. `eth-chainlist`

### VERIFIED — dependency and runtime use

The Extension recovery branch declares `@metamask/client-utils: ^2.0.2` and `eth-chainlist: ^0.0.795`; the lockfile resolves them to `2.0.2` and `0.0.795`. The exact `@metamask/client-utils@2.0.2` source declares `eth-chainlist: ^0.0.795` and imports `getChainById` in `packages/client-utils/src/mappers/helpers/caip.ts`.

The helper `getNativeAsset` uses the chain record's `nativeCurrency.symbol`, `nativeCurrency.decimals`, and `slip44` to construct CAIP native-asset metadata. The same package's `mapLocalTransaction` and fee helpers call `resolveNativeAssetId` / `getNativeAsset`. Extension's `ui/selectors/activity.ts` imports `mapLocalTransaction` and `mapKeyringTransaction` from `@metamask/client-utils`, and invokes `mapLocalTransaction` in its local-activity mapping paths.

The Extension's LavaMoat policy also grants `@metamask/client-utils` access to `eth-chainlist`. Therefore, the package is not unused: it is consumed transitively by client-utils for native-asset metadata and activity/fee mapping. No direct import from Extension source was found; that distinction does not negate the transitive runtime use.

### VERIFIED — not the Chainlist UI data source

The Extension's Chainlist picker uses `CHAIN_SPEC_URL = https://chainid.network/chains.json` through `useSafeChains` and its cache/validation path. Selecting a chain fills the network-add form; it does not call `eth-chainlist` to render the picker. These are separate data paths:

- Chainlist UI: live `chainid.network/chains.json` feed, filtered and passed into the add-network form.
- client-utils: the installed `eth-chainlist` snapshot, queried by chain ID for native-asset metadata.

### SECURITY OPEN GAP — pinned npm artifact

PkgRadar currently reports `eth-chainlist@0.0.795` as high risk with one `Js Ddns C2` finding, while it reports later `0.0.892` and `0.0.901` releases as low risk. The report says the exact matched indicators are not publicly shown. The inspected GitHub source for the .795 release has a simple static lookup module and a maintainer update script that downloads `chainid.network/chains.json`; two DDNS hostnames occur in AMA explorer metadata. This does not establish why PkgRadar flagged the release.

The published npm tarball for .795 was not independently inspected in this trace. Repository source is not proof that the published artifact is identical. Treat the high-risk finding as unresolved, not as confirmed malware or as a false positive. Do not run an install/build that fetches this pinned artifact until its exact published contents and integrity are reviewed.

The old `client-utils@2.0.2` range `^0.0.795` does not admit .892 or .901 under semver. Current upstream Extension has moved to `@metamask/client-utils@3.6.0`, whose dependency range is `eth-chainlist: ^0.0.892`; its lockfile also still contains a separate direct root `eth-chainlist@0.0.795` resolution. That version split is a dependency-hygiene/security gap to investigate, not a reason to change this recovery branch blindly.

## 3. Wagmi historical contribution

### VERIFIED

The user's `Ramyromel/wagmi#23` pull request is closed and merged. Its diff changes two documentation files only (32 additions, no deletions), adding WagmiProvider setup and TanStack Query/error-handling guidance. The merge commit is `33ae717c349f4d8257484df7792e0b9bc4c8d9f3`.

### DERIVED

This PR is evidence of a documentation contribution to the Wagmi project. It is not evidence of a MetaMask Extension runtime integration, a dependency change in the Extension, or code that should be cherry-picked into the Extension recovery branch.

## 4. BSC snapshot parent

### VERIFIED

The parent commit immediately preceding the coordinated SULAI snapshot marker in `Ramyromel/bsc` is `ea693dcefd7b03e983cbe97b9d644dab46e3ddd0`. Its subject is a merge of PR #17, a Snyk security update changing the Docker base image from Alpine `3.22.2` to `3.23.2`.

### DERIVED

This particular parent commit is a container-base-image maintenance change. It is not evidence of a MetaMask Extension integration, a chain configuration contribution, or a BSC protocol implementation change authored in that commit.

## 5. Current disposition

| Item                            | Proven role                                                                                                           | Recovery disposition                                                                                             |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `@metamask/foundryup`           | Installs configured Anvil binary for local development                                                                | Keep as a tooling dependency pending exact source/binary provenance check                                        |
| `@viem/anvil`                   | TypeScript wrapper around Anvil                                                                                       | Tooling dependency; not the binary                                                                               |
| `Ramyromel/foundry`             | Fork with coordinated snapshot marker                                                                                 | No direct Extension dependency proven                                                                            |
| `eth-chainlist`                 | Transitive runtime metadata source used by `@metamask/client-utils`; .795 has an unresolved high-risk scanner finding | Preserve required API behavior, but do not install pinned .795 until npm artifact review; no removal/update made |
| `Ramyromel/chains`              | Chain registry fork                                                                                                   | No direct consumption by the current safe-chain picker proven                                                    |
| `Ramyromel/wagmi#23`            | Merged docs-only contribution                                                                                         | Historical contribution, not an Extension code port                                                              |
| `Ramyromel/bsc` snapshot parent | Alpine image security maintenance                                                                                     | Not an Extension runtime integration                                                                             |

## 6. Next evidence tasks

1. Obtain and inspect the exact published `@metamask/foundryup@1.0.1` package source and compare its installer behavior with the Extension's checksums/configuration.
2. Inspect the exact published npm tarball and integrity for `eth-chainlist@0.0.795`; resolve the PkgRadar finding before any install or dependency update.
3. Inspect pre-snapshot commits in `Ramyromel/wagmi` and `Ramyromel/bsc` separately from the empty snapshot markers.
4. Trace the exact `@metamask/selected-network-controller@26.1.4` source before designing any network-selection change.

No application code or dependency files were changed. No tests, build, or binary installation were run as part of this trace.
