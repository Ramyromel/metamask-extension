# Exact Selected Network Controller Trace — 26.1.4

Date: 2026-12-19

## Evidence identity

The Extension lockfile resolves `@metamask/selected-network-controller` to `26.1.4`. The matching package source was inspected from the corresponding MetaMask/core release ref:

- Ref: `@metamask/selected-network-controller@26.1.4`
- Source: `packages/selected-network-controller/src/SelectedNetworkController.ts`
- Source blob: `bc2e50932367529b995c3682b2a4a04b28322bbc`
- Middleware source: `packages/selected-network-controller/src/SelectedNetworkMiddleware.ts`
- Package metadata confirms version `26.1.4`.

This closes the earlier version-parity gap for the selected-network controller. The findings below are based on the exact locked version, not the newer Core main branch.

## VERIFIED behavior in 26.1.4

1. **Persisted per-domain state.** The controller state is `domains: Record<Domain, NetworkClientId>`; metadata marks `domains.persist = true`.
2. **Existing DApp permissions are initialized.** During construction, it reads permitted subject names from PermissionController. Any domain missing from the saved `domains` map is assigned the globally selected network client ID.
3. **New DApp permissions are initialized.** On PermissionController subject-add patches, a newly permitted domain without a mapping is assigned the current global selected network client ID.
4. **Per-domain network choice is persisted.** `setNetworkClientIdForDomain` updates `state.domains[domain]`, then retargets that domain's provider and block-tracker proxies to the selected network client.
5. **Global selection is the fallback, not a continuously synchronized override.** `getNetworkClientIdForDomain` returns the stored domain mapping when present; otherwise it returns the globally selected network client ID.
6. **Permission removal clears the mapping.** When a permissioned subject is removed, the controller retargets any existing proxy to the globally selected client when available, removes the proxy if no global client exists, and deletes the domain mapping.
7. **Network configuration changes are handled.** If a configured network is removed, domains mapped to its client fall back to the global selected network. If a network configuration is replaced, affected domains are redirected to that network's default RPC endpoint.
8. **The MetaMask UI domain is special.** Setting a per-domain client for `METAMASK_DOMAIN` is rejected; its provider resolves to the globally selected network client.
9. **RPC middleware uses the request origin.** The middleware requires `req.origin`, looks up that domain's network client ID, and attaches it to the request.

## Consequences for the historical default-network proposal

- A module-level variable in a UI/helper module is not a compatible substitute for this controller's persisted state and messenger-driven lifecycle.
- A global default-network preference must be specified separately from the existing per-DApp remembered network. The current controller uses the global selected network as the initial value for newly permitted domains and as a fallback, but retains an existing domain mapping.
- Any proposed change must define whether it changes only the global selected network, the initial network assigned to new DApps, or existing per-DApp mappings. Those are distinct behaviors.
- Tests must cover persistence/restart, existing permissions on startup, new permission grants, permission removal, network removal, and network endpoint replacement—not only a getter/setter in memory.

## Recovery disposition

**VERIFIED:** The exact locked controller source is available and has the behaviors above.

**NOT AUTHORIZED / NOT DONE:** No controller code, UI behavior, dependency, or persisted-state migration has been changed. No PR was opened and no tests were run.

## Next step

Before implementing a default-network feature, recover the original product requirement and compare it with the exact Extension integration points and tests. Then prepare a minimal, isolated design and regression-test plan on the recovery branch.
