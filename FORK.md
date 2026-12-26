# About this fork

This repository is an **independent fork** of
[MetaMask/metamask-extension](https://github.com/MetaMask/metamask-extension).
It is **not** an official MetaMask or Consensys repository, and is not
affiliated with or endorsed by them. Official releases and support:
<https://metamask.io>.

## Policy

- `main` tracks upstream `main`. Upstream changes are merged in with a regular
  merge commit; history is never force-pushed or rewritten.
- Fork-only changes are small, isolated, and documented below, so that they do
  not conflict with upstream merges.
- Security issues in MetaMask itself must be reported to MetaMask through their
  official channels, not here.
- Never commit a Secret Recovery Phrase, private key, or `.metamaskrc` with real
  keys. `.metamaskrc` is git-ignored; keep it that way.

## Fork-only changes

| Area                                      | Change                                                                                                                                            | Why                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `app/scripts/lib/metaRPCClientFactory.ts` | Tolerate a malformed JSON-RPC `error` object (null, string, number, bad `code`) instead of throwing and leaving the request pending. Tests added. | Robustness bug found in review.                             |
| `.devcontainer/`                          | Build from a Dockerfile that drops the stale Yarn apt source.                                                                                     | `apt-get update` exited 100 (NO_PUBKEY) in the stock image. |
| `.github/FUNDING.yml`                     | Sponsor link points to the fork owner.                                                                                                            | Fork ownership.                                             |
| `.github/workflows/main.yml`              | Hourly overnight cron runs only on `MetaMask/metamask-extension`.                                                                                 | Cron fails on forks and wastes Actions minutes.             |
| `docs/recovery/`                          | Evidence notes from the repository recovery investigation.                                                                                        | Provenance of the fork's history.                           |

## Keeping in sync

On GitHub: **Sync fork → Update branch** (never "Discard commits"). Or locally:

```sh
git remote add upstream https://github.com/MetaMask/metamask-extension.git
git fetch upstream
git merge upstream/main   # then push normally, no force
```
