# architecture.md — explain repository shape and copy boundaries

## Repository form

This public repository is a code-repository overlay around two shipped products:

- `skills/*/SKILL.md` contains seven installable Claude Code skills.
- `template/agentic-os/` contains the vault operating layer delivered to each installation.

`docs/` holds public assets. `README.md` is the public landing page. Root ICM files route contributors but do not replace either product.

## Installer boundary

`setup.sh` discovers each immediate subdirectory of `skills/` and copies only its `SKILL.md` into `~/.claude/skills/<name>/SKILL.md`. It separately copies `template/agentic-os/` as a directory into the selected vault.

Paths inside `skills/` and `template/` are therefore public interfaces. Do not move or rename their existing contents during repository-structure work. A new contract beside those contents is safe because it does not change the paths the installer reads.

## Runtime boundary

The copied vault contains an optional local dashboard and opt-in headless automations. Runtime behavior remains in `template/agentic-os/`; repository routing documents describe it but do not modify it.
