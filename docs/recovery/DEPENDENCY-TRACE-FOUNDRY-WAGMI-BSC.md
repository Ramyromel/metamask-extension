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

### VERIFIED

The Extension's `package.json` declares `eth-chainlist: ^0.0.795` as a production dependency, and the lockfile resolves the dependency to `0.0.795`.

### OPEN GAP

A targeted source-code search did not establish a direct import or call site for `eth-chainlist`. A failed or empty code-search result is not proof that the package is unused. Its runtime/build/test use must be located before proposing removal, replacement, or wiring it to `Ramyromel/chains`.

The current safe-chain picker path previously inspected obtains chain data from `https://chainid.network/chains.json` through its cache/validation hook. That is a distinct, directly observed source path; it does not prove that the picker consumes the `eth-chainlist` package or the user's `chains` fork.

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

| Item | Proven role | Recovery disposition |
|---|---|---|
| `@metamask/foundryup` | Installs configured Anvil binary for local development | Keep as a tooling dependency pending exact source/binary provenance check |
| `@viem/anvil` | TypeScript wrapper around Anvil | Tooling dependency; not the binary |
| `Ramyromel/foundry` | Fork with coordinated snapshot marker | No direct Extension dependency proven |
| `eth-chainlist` | Declared production dependency, exact call site unresolved | Keep; locate usage before any change |
| `Ramyromel/chains` | Chain registry fork | No direct consumption by the current safe-chain picker proven |
| `Ramyromel/wagmi#23` | Merged docs-only contribution | Historical contribution, not an Extension code port |
| `Ramyromel/bsc` snapshot parent | Alpine image security maintenance | Not an Extension runtime integration |

## 6. Next evidence tasks

1. Obtain and inspect the exact published `@metamask/foundryup@1.0.1` package source and compare its installer behavior with the Extension's checksums/configuration.
2. Locate the actual `eth-chainlist` import/call site using a complete repository search (including generated/config/test paths).
3. Inspect pre-snapshot commits in `Ramyromel/wagmi` and `Ramyromel/bsc` separately from the empty snapshot markers.
4. Trace the exact `@metamask/selected-network-controller@26.1.4` source before designing any network-selection change.

No application code or dependency files were changed. No tests, build, or binary installation were run as part of this trace.
