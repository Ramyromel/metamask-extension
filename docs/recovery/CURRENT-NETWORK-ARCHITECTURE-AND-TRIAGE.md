# MetaMask Extension Recovery — Current Network Architecture and Candidate Triage

**Date checked:** 2026-12-19  
**Repository:** `Ramyromel/metamask-extension`  
**Working branch:** `recovery/metamask-v4-inventory-2026-12-19`

## 1. Current network architecture — verified source observations

The current Extension source is no longer organized around one global network selection alone.

### 1.1 Per-domain selected network

The Extension initializes `SelectedNetworkController` from persisted state:

- `app/scripts/messenger-client-init/selected-network-controller-init.ts`
- It passes `persistedState.SelectedNetworkController` to the controller.
- It creates a `WeakRefObjectMap` for domain-specific provider proxies.

The Extension locks `@metamask/selected-network-controller@26.1.4`. The currently inspected `MetaMask/core` main source for that controller is a newer package version, so its detailed implementation must be checked against the exact 26.1.4 package before code changes are proposed.

The inspected Core controller implementation has these properties:

- Its persisted state is `domains: Record<Domain, NetworkClientId>`.
- The state metadata marks `domains.persist = true`.
- It maps a DApp domain/origin to its selected network client.
- When a permissioned domain has no stored mapping, it initializes that domain from the globally selected network.
- Subsequent network selection is stored per domain.
- If a network is removed, the domain mapping falls back to the globally selected network.

This establishes the architectural distinction:

- **Global selection** is a fallback/default used when a domain first receives a mapping.
- **Per-domain selection** is persisted and can differ across DApps.

### 1.2 Network configuration and multichain controllers

The Extension directly depends on:

- `@metamask/network-controller@36.0.0`
- `@metamask/selected-network-controller@26.1.4`
- `@metamask/multichain-network-controller@3.2.4`

The current network UI reads multichain network configuration and the selected multichain network chain ID. The Extension also initializes a separate `MultichainNetworkController`.

This means a new “default network” feature must define its scope precisely:

- default global network for the wallet UI;
- initial network assigned to a newly permissioned DApp;
- per-DApp remembered network;
- or a preferred network used by a particular flow.

Those are not interchangeable requirements.

## 2. Chain metadata source — important correction

The current Extension defines:

```ts
export const CHAIN_SPEC_URL = 'https://chainid.network/chains.json';
```

The current `useSafeChains` hook fetches that URL through `fetchWithCache`, caches the result for one day, and gates loading through `getUseSafeChainsListValidation`. The network picker consumes this hook and filters the fetched records before offering networks.

The user's `Ramyromel/chains` snapshot repository identifies itself as package `@ethereum-lists/chains` and exports data from `_data/chains`.

The Extension's `package.json` also lists `eth-chainlist@^0.0.795`, but focused source searches did not locate a direct import/use site for that package. This remains an open dependency-tracing item.

Evidence-supported conclusions:

- **VERIFIED:** the current network picker obtains its safe-chain list from `CHAIN_SPEC_URL`, currently `https://chainid.network/chains.json`.
- **VERIFIED:** the user's `chains` fork is a different package/repository identity, `@ethereum-lists/chains`.
- **VERIFIED:** `eth-chainlist@0.0.795` is present in the Extension manifest and lockfile.
- **OPEN GAP:** whether `eth-chainlist` is used by a less obvious script/test/build path or is a stale direct dependency.
- **NOT ESTABLISHED:** that the Extension's current safe-chain picker consumes the user's `Ramyromel/chains` fork.

Do not replace `CHAIN_SPEC_URL` or change chain data sourcing until provenance, schema compatibility, RPC safety filtering, and the existing validation feature flag have been reviewed.

## 3. Foundry and Anvil — developer tooling evidence

The Extension's `package.json` contains:

- `@metamask/foundryup@^1.0.1`
- `@viem/anvil@^0.0.10`
- script `foundryup: yarn mm-foundryup`
- `postinstall` invokes `yarn foundryup` outside CI.
- script `anvil` invokes `node_modules/.bin/anvil`.

This is direct evidence that Foundry/Anvil tooling participates in the Extension's developer/test workflow. It does not establish that the user's `Ramyromel/foundry` fork supplies the installed package or binary. That source/version/download chain remains to be traced.

## 4. Candidate branch triage

The branch `salim/add-new-default-networks` exists in the fork, but its branch commit is authored by `salimtb`, not Ramyromel. Comparing it with the fork's current `main` reports:

- 8 commits ahead;
- 10,591 commits behind;
- only four files changed in the comparison summary;
- the visible changes include onboarding welcome content, a multi-RPC test, and privacy snapshot data, not a clear default-network feature implementation.

**Disposition:** exclude this branch from the user's recovery candidates for now. Its name is not evidence that it implements the requested historical feature, and its divergence makes blind cherry-picking inappropriate.

## 5. User-authored upstream PR inventory

A GitHub API search for PRs authored by `Ramyromel` in `MetaMask/metamask-extension` returned three PRs:

| PR     | Title                                        | State              | Disposition                                                                          |
| ------ | -------------------------------------------- | ------------------ | ------------------------------------------------------------------------------------ |
| #28641 | Add default network setting in settings      | Closed, not merged | Historical product intent only; implementation is not suitable to restore unchanged. |
| #28667 | Automate rebase process and handle conflicts | Closed, not merged | Do not restore the old automation unchanged.                                         |
| #26560 | fix: package.json to reduce vulnerabilities  | Closed, not merged | Historical dependency update; re-evaluate current dependency graph instead.          |

No upstream user-authored commits were returned by the corresponding commit search. This does not rule out work in private repositories, unindexed refs, or other identities; it bounds the currently verified public upstream contribution trail.

## 6. Recovery decisions

1. **Do not port PR #28641 as written.** Its module-level in-memory default is not a persistence-safe implementation and does not model the current per-domain network state.
2. If the desired feature is still relevant, write acceptance criteria first and determine whether it controls:
   - the global wallet UI selection;
   - the initial network for newly connected DApps;
   - or per-DApp remembered selection.
3. Trace the exact locked `@metamask/selected-network-controller@26.1.4` source before modifying controller behavior.
4. Trace the `eth-chainlist` package's actual import/use path and provenance before removing or replacing it.
5. Trace `@metamask/foundryup` package source and the Anvil binary version/download path before touching the Foundry fork.
6. Do not cherry-pick `salim/add-new-default-networks` or any branch based on its name alone.

## 7. Verification boundary

- **VERIFIED:** current Extension network UI uses `useSafeChains` and the `CHAIN_SPEC_URL` constant.
- **VERIFIED:** current Extension initializes `SelectedNetworkController` from persisted state.
- **VERIFIED:** current Core main controller source persists per-domain network mappings; exact parity with the Extension's locked package version remains to be checked.
- **VERIFIED:** the Extension manifest/lockfile contain the listed network and Foundry/Anvil package versions.
- **VERIFIED:** `salim/add-new-default-networks` is a divergent candidate branch authored by `salimtb`, with no verified match to the user's old PR.
- **OPEN GAP:** no local dependency install, build, unit tests, integration tests, or E2E tests were run in this investigation.
- **OPEN GAP:** no application code has been changed or ported.
