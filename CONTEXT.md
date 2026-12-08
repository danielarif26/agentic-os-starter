# CONTEXT.md — define the repository overlay

This is a code-repository overlay for a public Agentic OS starter. The overlay adds small routing files and folder contracts without moving the installer inputs or the scaffold that users clone.

## Where things live

| Path | Role |
|---|---|
| `README.md` | Human-facing product, install, and usage guide |
| `setup.sh` | Installer that copies the shipped skills and `template/agentic-os/` scaffold |
| `skills/` | Source skill packages; contract in [skills/CONTEXT.md](skills/CONTEXT.md) |
| `template/` | Vault scaffold copied by the installer; contract in [template/CONTEXT.md](template/CONTEXT.md) |
| `docs/` | Public documentation assets; contract in [docs/CONTEXT.md](docs/CONTEXT.md) |
| `_shared/` | Stable architecture, rules, and validation commands |
| `_templates/` | Blank ICM contract starters retained for future workspaces |
| `_tools/` | Repository-local validation scripts |
| `_archive/` | Superseded material retained with reasons |

## Status source

Repository status is the working-tree diff plus the validation commands in [_shared/commands.md](_shared/commands.md). No generated tracker or separate status document is authoritative.
