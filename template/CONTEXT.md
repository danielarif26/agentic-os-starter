# template/CONTEXT.md — define the vault-scaffold contract

## Purpose
Provide the reusable `agentic-os/` vault operating layer that the installer copies into a user's vault.

## Inputs
- Working: `template/agentic-os/` — root map, conventions, workflow audit, skills registry, memory folders, automations, dashboard, and scripts.
- Reference: `setup.sh` — copy command and optional `VAULT_DIR` argument; its default destination is the local my-vault directory.

## Process
1. `setup.sh` creates the destination vault directory.
2. It copies `template/agentic-os` to `<VAULT_DIR>/agentic-os` and makes `scripts/run-automation.sh` executable when supported.
3. The user reads `<VAULT_DIR>/agentic-os/index.md`, then fills the audit and uses the scaffolded skills, loops, and dashboard.

## Outputs
- `<VAULT_DIR>/agentic-os/` containing the copied vault map, notes, registries, automations, dashboard, and scripts.

## Check
Run `node --check template/agentic-os/dashboard/server.mjs` and inspect `template/agentic-os/index.md` plus each folder `index.md` before distribution.
