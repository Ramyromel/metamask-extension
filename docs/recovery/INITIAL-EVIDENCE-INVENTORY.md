# MetaMask Extension Recovery — Initial Evidence Inventory

**Date:** 2026-12-19  
**Status:** Initial read-only investigation recorded; no application code changed.  
**Working branch:** `recovery/metamask-v4-inventory-2026-12-19`

## 1. Recovery constraints

- Preserve the existing fork state; do not force-push, reset, or rebase the default branch.
- Treat each historical repository and branch as a candidate until a dependency, import, workflow, commit, or PR proves its role.
- Port historical changes only after checking them against the current MetaMask architecture and tests.
- This inventory records evidence and open questions; it is not a claim that the extension builds or that recovery is complete.

## 2. Current fork position

Repository: `Ramyromel/metamask-extension`  
Default branch: `main`  
Observed package version: `13.52.0`  
Observed package manager: Yarn 4.14.1.

GitHub compare result checked on 2026-12-19:

- Upstream base: `MetaMask/metamask-extension:main`
- Fork head: `Ramyromel/metamask-extension:main`
- Fork ahead: **0 commits**
- Fork behind: **1,270 commits**
- Merge base: `679bc4e66c70f2ef1f8134ae360051cbe00395d4`
- Upstream comparison head: `d6b3eac1740c98e6a8e9e35bea3bfe492e41f027`

**Conclusion:** the fork's default branch contains no fork-only commits relative to the compared upstream main. Do not attempt a blind 1,270-commit rebase or merge. Recovery work should happen on isolated branches and be ported selectively.

## 3. SULAI v4 snapshot findings

The name `sulai-v4-snapshot-20260202` is a branch name, not a standalone repository. The branch was confirmed in these repositories:

| Repository                      | Snapshot commit                            |
| ------------------------------- | ------------------------------------------ |
| `Ramyromel/wagmi`               | `7ffd52ea82fc11718e9cf131747e0cd66add78fc` |
| `Ramyromel/chains`              | `902986c71137d1ba1222ad1cfe988024b69db7cb` |
| `Ramyromel/foundry`             | `04dff2586aae5b5a77cb825715ca98e57b26a67c` |
| `Ramyromel/assets`              | `036030bc57c15b4f851abe793c9b3c15c1454383` |
| `Ramyromel/bsc`                 | `b5e35a48be98b02df22eeb134b24880ba72db14d` |
| `Ramyromel/metamask-docs`       | `ccc0876063ed3b3f78c75341335c90b3d10339fa` |
| `Ramyromel/support-metamask-io` | `f5719fa75a4c58a59938abf4c6cd3566b85d582b` |

For all seven repositories, comparing the snapshot commit to its immediate parent returned one commit ahead and **zero changed files**. The shared commit message is `snapshot(v4): safe archive state`.

**Conclusion:** this is a coordinated archival checkpoint, not a synchronized code change. The meaningful state to investigate is the tree immediately before each snapshot commit and the history leading to it.

A branch search for `sulai` in `Ramyromel/metamask-extension` returned no matching branch. This does not prove no related work ever existed there; it means the named snapshot was not found in the extension fork's branch search.

## 4. Current extension dependency evidence

The fork's current `main/package.json` directly lists:

- `viem` — `^2.21.8`
- `ethers` — `^5.7.0`
- `eth-chainlist` — `^0.0.795`
- `@viem/anvil` — `^0.0.10`
- `@metamask/foundryup` — `^1.0.1`

The same manifest does **not** list `wagmi` as a direct dependency.

The `wagmi` snapshot manifest lists `viem` and `@viem/anvil` among its development dependencies. This establishes an ecosystem/tooling relationship, but does not establish that the extension imports or depends on the Wagmi package.

## 5. Historical MetaMask pull requests

### PR #28641 — Add default network setting in settings

- Closed, not merged.
- Two commits; three files; 69 additions.
- The proposed implementation stores the selected default in a module-level variable and tests the in-memory getter/setter.
- The patch does not demonstrate persistence across extension reloads or integration with the current selected-network controller.
- Current extension network UI uses multichain network configuration and selected-network state.

**Disposition:** preserve as historical product intent, but do not cherry-pick the implementation. Re-evaluate the feature against the current controller/state architecture if it remains a desired requirement.

### PR #28667 — Automate rebase process and handle conflicts

- Closed, not merged.
- The script accepts the incoming `package-lock.json` wholesale and does not actually resolve arbitrary source conflicts.
- The workflow references a setup action through a moving `@main` ref.

**Disposition:** do not restore this automation as written. Any replacement must fail closed on conflicts, preserve lockfile consistency, pin third-party actions, and require explicit review of resolutions.

### PR #26560 — package.json vulnerability-related updates

- Closed, not merged.
- The patch updates old dependency versions from the 2024 dependency graph.

**Disposition:** historical evidence only. Reassess vulnerabilities and versions against the current lockfile; do not apply the old version bumps directly.

## 6. Next investigation sequence

1. Inspect the parent trees and preceding history for all seven SULAI snapshot repositories.
2. Build a dependency/evidence graph linking `metamask-extension`, `wagmi`, `chains`, `assets`, `foundry`, `bsc`, and the documentation repositories.
3. Identify extension branches and PRs containing user-authored changes that are not represented on the fork's default branch.
4. Compare each candidate change with current upstream source and dependency versions.
5. Port one minimal change at a time to a dedicated recovery branch and require targeted tests plus CI evidence.

## 7. Verification status

- **VERIFIED:** fork relationship, default branch, package version and listed direct dependencies from the fetched manifest.
- **VERIFIED:** upstream comparison reports the fork 1,270 commits behind and zero commits ahead.
- **VERIFIED:** seven SULAI snapshot refs and zero-file diffs against their immediate parents.
- **VERIFIED:** the three historical PRs above are closed and not merged.
- **OPEN GAP:** no local build, unit test, integration test, or end-to-end test has been run as part of this initial investigation.
- **OPEN GAP:** no candidate historical change has yet been ported or proven compatible with current upstream.
