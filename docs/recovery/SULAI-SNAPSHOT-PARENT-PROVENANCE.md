# SULAI v4 Snapshot — Parent Provenance

**Date checked:** 2026-12-19  
**Working branch:** `recovery/metamask-v4-inventory-2026-12-19`

## Finding

The `sulai-v4-snapshot-20260202` commits are empty marker commits. Looking one commit earlier in each repository shows that the snapshot did not capture a coordinated implementation authored by the user. The parent commits came from a mixture of upstream maintainers and a small number of user-merged dependency-maintenance PRs.

| Repository            | Parent commit                              | Parent author     | Parent date | Parent commit subject                               | What this indicates                                                                                                    |
| --------------------- | ------------------------------------------ | ----------------- | ----------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `wagmi`               | `8426eaf4b6c51b5a817e0d7612bdf8ad79611191` | Ramyromel         | 2025-12-26  | Merge PR #72 from a Snyk fix branch                 | User activity is visible, but this parent is dependency remediation, not evidence of a MetaMask Extension integration. |
| `chains`              | `57bf01d0352cd05f8b8f40a2f632456adac4f84b` | yejunyu           | 2026-02-01  | POC CHAIN testnet (#8033)                           | Snapshot was placed on top of upstream chain-registry activity.                                                        |
| `foundry`             | `38c5bee70da5b4fff7f61caf251123b1d494d3be` | onbjerg           | 2026-02-02  | ci(bench): use depot runner for benchmarks (#13288) | Snapshot was placed on top of upstream Foundry development.                                                            |
| `assets`              | `a5a8877ecbdeb5929a59de72506d51f33ac286a7` | curiouschonk      | 2026-01-31  | Internal token registry update (#35313)             | Snapshot was placed on top of upstream Trust Wallet asset-registry activity.                                           |
| `bsc`                 | `ea693dcefd7b03e983cbe97b9d644dab46e3ddd0` | Ramyromel         | 2026-01-17  | Merge PR #17 from a Snyk Dockerfile fix branch      | User activity is visible, but it is dependency/container maintenance, not evidence of Extension runtime integration.   |
| `metamask-docs`       | `030b8127c21cc60930fa3a37b8a985598fca8bf0` | AyushBherwani1998 | 2026-02-02  | Update Advanced Permissions actions                 | Snapshot was placed on top of upstream documentation work.                                                             |
| `support-metamask-io` | `4f0f5a9f71b0bdbd02b988d06fb360437113e522` | mapachurro        | 2025-03-21  | Update README.md                                    | Snapshot marker was added long after the last parent commit visible in the inspected history sample.                   |

## Repository roles from their README / manifest evidence

- `chains`: EVM chain registry. Its README describes per-chain JSON files named using CAIP-2 identifiers and containing chain/RPC metadata.
- `assets`: Trust Wallet token and asset metadata/logo repository.
- `bsc`: BNB Smart Chain, described as a Go-Ethereum fork.
- `metamask-docs`: MetaMask developer documentation site built with Docusaurus.
- `support-metamask-io`: MetaMask Help Center content repository; its README says the site implementation is private and this repository is for content contributions.
- `foundry`: Foundry developer toolchain repository.
- `wagmi`: the inspected snapshot manifest contains `viem` and `@viem/anvil` as development dependencies. The extension manifest does not list `wagmi` as a direct dependency.

## Relationship assessment

| Candidate                         | Assessment                                                                                                                                                                     | Evidence level                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| `wagmi` → Extension               | No direct dependency found in the Extension manifest. Possible adjacent dapp/testing ecosystem; actual use remains unproven.                                                   | OPEN GAP                             |
| `chains` → Extension              | Chain-registry role is relevant to network metadata. Extension directly lists `eth-chainlist`, but the exact source/package relationship to this fork has not yet been proven. | DERIVED / OPEN GAP                   |
| `foundry` → Extension             | Plausible development-tool relationship: Extension directly lists `@metamask/foundryup` and `@viem/anvil`. Exact source/build coupling remains to be traced.                   | DERIVED                              |
| `assets` → Extension              | Asset metadata is adjacent to wallet token display, but a direct dependency/import path from this fork is not yet proven.                                                      | OPEN GAP                             |
| `bsc` → Extension                 | BNB Smart Chain node implementation is infrastructure, not established Extension source dependency.                                                                            | OPEN GAP                             |
| `metamask-docs` → Extension       | Documentation ecosystem link, not runtime dependency.                                                                                                                          | VERIFIED role; no runtime link shown |
| `support-metamask-io` → Extension | Help-center content workflow, not Extension runtime dependency.                                                                                                                | VERIFIED role; no runtime link shown |

## Next evidence to collect

1. Inspect the user-authored commits and PRs in `wagmi` and `bsc` to determine whether any change was intended for Extension integration.
2. Trace `eth-chainlist` from the Extension lockfile to its published source and determine whether it consumes the `Ramyromel/chains` fork.
3. Trace `@metamask/foundryup` and `@viem/anvil` to the exact Foundry binaries/commands used by Extension scripts and tests.
4. Search historical Extension branches and PR commits for imports, scripts, workflow references, and test fixtures that identify the original integration boundary.

## Non-conclusions

- A shared snapshot branch name does not prove that the repositories formed one application.
- A matching ecosystem or technology does not prove a dependency.
- An upstream parent commit does not establish that the user authored or integrated that code.
