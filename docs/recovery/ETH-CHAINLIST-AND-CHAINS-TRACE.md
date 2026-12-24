# ETH-CHAINLIST and Ramyromel/chains — Evidence Trace

Date: 2026-12-19
Target branch: `recovery/metamask-v4-inventory-2026-12-19`

## Executive conclusion

There are two distinct Chainlist data paths in the Extension. The Chainlist network picker fetches the live `chainid.network/chains.json` endpoint directly. Separately, `eth-chainlist` is a real runtime dependency of `@metamask/client-utils`, which uses chain records to resolve native-asset metadata (symbol, decimals, and SLIP-44 coin type) while mapping transaction activity and fees.

The SULAI snapshot branch in `Ramyromel/chains` is an archival marker over upstream registry data, not a proven branch of custom chain definitions. The four sampled native-asset records match the pinned npm dataset's native metadata; two of the four have different RPC lists. No unique chain data or Extension integration authored in the user's fork was established.

**Security hold:** the exact pinned `eth-chainlist@0.0.795` has an unresolved high-risk PkgRadar finding. Do not install or execute this pinned artifact until the published npm tarball is independently reviewed. No install was run during this trace.

## 1. Exact Extension integration

### 1.1 Chainlist UI — live registry feed

Verified source paths on the recovery branch:

- `shared/constants/network.ts`: `CHAIN_SPEC_URL = 'https://chainid.network/chains.json'`.
- `ui/components/multichain/networks-form/use-safe-chains.ts`: fetches the chain spec through the cache/validation path; the cache lifetime is one day.
- `ui/pages/networks/chainlist-network-picker.tsx`: consumes the safe-chain list and filters usable RPC/explorer URLs.
- `ui/pages/networks/networks-page.tsx`: `handleChainlistNetworkSelect` converts the selected record into a network form. It selects the first usable RPC URL, populates chain ID, ticker and explorer fields, then moves to the add form. It does not directly persist the network at selection time.

The picker is controlled by the `extensionUxChainlist` remote feature flag. The safe-chain validation preference is read separately through `getUseSafeChainsListValidation`.

This path does not import `eth-chainlist`. It obtains the chain list from the live `chainid.network` endpoint.

### 1.2 Native-asset metadata — transitive eth-chainlist use

The recovery branch manifest and lockfile resolve:

- `@metamask/client-utils`: `2.0.2`
- `eth-chainlist`: `0.0.795`

The exact Core release `@metamask/client-utils@2.0.2` declares `eth-chainlist: ^0.0.795`. Its `packages/client-utils/src/mappers/helpers/caip.ts` imports `getChainById` from `eth-chainlist`.

The function `getNativeAsset` reads the selected chain record's:

- `nativeCurrency.symbol`
- `nativeCurrency.decimals`
- `slip44`

It uses these values to construct a CAIP native-asset identifier. `resolveNativeAssetId` also consults this lookup as part of its EVM fallback behavior.

The dependency is reached from Extension code:

1. `ui/selectors/activity.ts` imports `mapLocalTransaction` and `mapKeyringTransaction` from `@metamask/client-utils`.
2. The selector invokes `mapLocalTransaction` in its local activity mapping paths.
3. `mapLocalTransaction` uses `resolveNativeAssetId` for native-token activity metadata and uses the fee helpers.
4. The fee helper `toNetworkFee` calls `getNativeAsset`, which calls `getChainById` from `eth-chainlist`.

The recovery branch's LavaMoat policy also grants `@metamask/client-utils` access to `eth-chainlist`.

**Disposition:** `eth-chainlist` is not an unused dependency. Its role is native-asset metadata within client-utils, not the Chainlist network picker.

## 2. What the eth-chainlist package actually contains

The inspected `poowf/eth-chainlist` release commit is `cbe730f4b008298e89ec2738d598a344aff75e5f`, with package version `0.0.795` (2026-07-27).

Repository source inspected:

- `src/index.js`: loads a local data array and exposes `rawChainData`, `getChainById`, `getChainByNetworkId`, `getChainByName`, and `getChainByShortName`.
- `src/data/chain.js`: static EVM chain metadata; 2,664 chain records in the inspected version.
- `scripts/update.js`: maintainer update script downloads `https://chainid.network/chains.json` and regenerates `src/data/chain.js`.

The package's data is therefore a generated snapshot of the same upstream chain registry endpoint used directly by the Extension's Chainlist UI. It is not generated from `Ramyromel/chains`.

The repository source does not contain an aggregate `chains.json` artifact in the SULAI snapshot branch. That branch contains per-chain JSON records and project build files. Pointing Extension's `CHAIN_SPEC_URL` at the fork would require a separate aggregation/hosting path and a deliberate source change; the existing UI does not consume the fork directly.

## 3. Dataset comparison

Snapshot branch: `Ramyromel/chains@sulai-v4-snapshot-20260202`
Pinned package: `eth-chainlist@0.0.795`

The snapshot contains 2,502 per-chain JSON files. The npm package data contains 2,664 chain records. These counts are from different representations and dates; they are not by themselves a full semantic diff.

Four representative records were compared directly:

| Chain ID | Chain           | Snapshot native metadata    | Package native metadata     | RPC endpoints: snapshot / package |
| -------: | --------------- | --------------------------- | --------------------------- | --------------------------------: |
|        1 | Ethereum        | ETH / 18 / SLIP-44 60       | ETH / 18 / SLIP-44 60       |                           18 / 18 |
|       56 | BNB Smart Chain | BNB / 18 / SLIP-44 714      | BNB / 18 / SLIP-44 714      |                           15 / 15 |
|      137 | Polygon         | POL / 18 / SLIP-44 966      | POL / 18 / SLIP-44 966      |                            12 / 9 |
|     8453 | Base            | ETH / 18 / no SLIP-44 field | ETH / 18 / no SLIP-44 field |                             6 / 8 |

For these samples, the fields consumed by `getNativeAsset` match. Polygon and Base have different RPC lists, but RPC endpoints are not used by this client-utils native-asset lookup. They matter to the separate Chainlist UI path, which reads the live endpoint.

**Important limitation:** this is a representative comparison, not a complete 2,502-record semantic diff. No claim is made that all chain records match.

## 4. SULAI snapshot and fork history

### 4.1 Snapshot marker

- Snapshot branch: `sulai-v4-snapshot-20260202`.
- Marker commit: `902986c71137d1ba1222ad1cfe988024b69db7cb`.
- Message: `snapshot(v4): safe archive state`.
- Parent: `57bf01d0352cd05f8b8f40a2f632456adac4f84b` (upstream chain-registry commit dated 2026-02-01 in the earlier parent-provenance trace).
- The marker commit has no file changes relative to its parent.

### 4.2 Branch comparisons

- `Ramyromel/chains:master` compared with `sulai-v4-snapshot-20260202`: snapshot is 1 commit ahead and 430 behind; merge base `57bf01d0352cd05f8b8f40a2f632456adac4f84b`.
- `Ramyromel/chains:master` compared with `ethereum-lists/chains:master`: fork is 0 commits ahead and 378 behind; merge base `4fcb7728ebcd0b9d644aca4b92c34db9db7cb02e`.

The snapshot branch is an archival pointer to an upstream data state. The fork's master does not contain unique commits ahead of upstream at the comparison point.

### 4.3 User-authored PR history

The repository PR search for author `Ramyromel` returned three PRs:

| PR                                                 | Merged | Date merged | Actual change                       |
| -------------------------------------------------- | ------ | ----------- | ----------------------------------- |
| [#1](https://github.com/Ramyromel/chains/pull/1)   | Yes    | 2024-11-01  | One-line `ajv` devDependency update |
| [#73](https://github.com/Ramyromel/chains/pull/73) | Yes    | 2026-01-31  | One-line `ajv` devDependency update |
| [#80](https://github.com/Ramyromel/chains/pull/80) | Yes    | 2026-03-08  | One-line `ajv` devDependency update |

All three change only the `ajv` devDependency from `^8.11.0` to `^8.17.1`; none changes chain JSON, RPC endpoints, icons, or chain validation logic. PR #73 predates the snapshot; PR #80 postdates it.

Branch-name searches found the SULAI snapshot branch and no branch name containing `Ramyromel`. Sampled other branch tips (including `add_kintsugi`, `add_more_icons`, `endbug_fix*`, and `fix_rebase_*`) point to commits authored by upstream maintainers such as `ligi` or `Thanwa J`, not the user. This sampled branch check is not a claim that every historical branch has been exhaustively reviewed.

## 5. Security finding: eth-chainlist@0.0.795

PkgRadar's version-specific report rates `eth-chainlist@0.0.795` high risk, with one `Js Ddns C2` finding. Its report describes the signal as code that opens a reverse shell or runs commands received over the network. It says no install lifecycle script is declared and does not publish the exact matched indicator without account access.

PkgRadar lists `0.0.892` and `0.0.901` as low risk in its scan history. The current upstream Extension lockfile has two resolutions: direct root `eth-chainlist@0.0.795` and transitive `eth-chainlist@0.0.892` through `@metamask/client-utils@3.6.0`. Current Core `@metamask/client-utils@3.6.0` declares `eth-chainlist: ^0.0.892`.

The inspected GitHub source for .795 has a static lookup entry point and a maintainer update script. Two DDNS hostnames appear as AMA explorer metadata. This observation does not prove those URLs caused the scanner finding. The exact published npm tarball was not inspected in this trace, so the GitHub source cannot be treated as proof of the npm artifact's contents.

**Security disposition: OPEN GAP.** Do not install or execute the pinned `0.0.795` artifact until its exact npm tarball, integrity, and matched behavior are independently reviewed. Do not label it confirmed malware or a false positive based on the available evidence. No dependency change was made.

## 6. Recovery decisions

1. **Keep the semantic dependency role:** client-utils requires chain metadata for native-asset IDs and transaction/fee mapping. Do not remove `eth-chainlist` based on the absence of a direct import in Extension source.
2. **Hold the pinned artifact:** do not run `yarn install` or another operation that fetches `eth-chainlist@0.0.795` until the published artifact is reviewed.
3. **Do not wire the snapshot branch into the picker:** the picker already uses the live `chainid.network` feed; the snapshot is older and has no proven custom records.
4. **If updating dependencies:** treat `@metamask/client-utils` and its `eth-chainlist` range as a unit. The old `^0.0.795` range does not admit `0.0.892` or `0.0.901`; do not force a resolution without compatibility tests and a reviewed artifact.
5. **Preserve regression behavior:** any data-source replacement must retain chain-ID lookup, native symbol/decimals, SLIP-44 selection, the testnet SLIP-44:1 fallback, and zero-address fallback behavior covered by client-utils tests.

## 7. Next evidence tasks

1. Obtain the exact published npm tarball for `eth-chainlist@0.0.795`, verify its integrity against the lockfile, and compare all published files with the GitHub release source before any install.
2. Trace the historical Extension commits that introduced `useSafeChains`, `CHAIN_SPEC_URL`, and the Chainlist add form to identify whether any old Extension branch contains a distinct implementation worth recovering.
3. Reconcile the direct root `eth-chainlist@0.0.795` entry with the transitive `@metamask/client-utils` dependency and its LavaMoat policy; do not remove either until full usage and policy impact are verified.

## 8. Execution boundary

No application code, dependency manifest, lockfile, or workflow was changed. No package installation, build, or tests were run. This phase produced documentation and evidence only.

## 9. Follow-up: published npm artifact inspected (2026-12-21)

This section updates the **OPEN GAP** in section 5 and next evidence task 1 in section 7. The tarball was downloaded with `npm pack` and inspected statically; nothing in it was executed.

- **VERIFIED:** the tarball's SHA-512 matches the registry `dist.integrity` (`sha512-iIpZ7Tlt5dgTzYFnF71n4SxwShvOpf4fjNZtIAwismz0/BnweRsQQTVGJM3R4ecd0X2422DoB1Cm9JU6QFG8mw==`).
- **VERIFIED:** it has six files. `index.js` contains lookup functions over `./data/chain`; an AST walk of `data/chain.js` found only literals, arrays, objects and the export (no calls or functions).
- **VERIFIED:** `package.json` declares no `preinstall`, `install` or `postinstall` script.
- **DERIVED:** the artifact contains no reverse-shell or remote-command code, so the PkgRadar rating is most likely a false positive. The install hold in section 5 can be lifted for this artifact.
- **UNVERIFIED:** the safety of the RPC and explorer URLs listed in the data; the Yarn lockfile checksum was not independently recomputed; the PkgRadar report was not re-read.
- **OPEN GAP:** comparison of the published files with the GitHub release source.
