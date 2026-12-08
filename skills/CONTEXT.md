# skills/CONTEXT.md — define the skill-package contract

## Purpose
Define the seven self-improving Claude Code skills that `setup.sh` installs.

## Inputs
- Working: `skills/*/SKILL.md` — one skill package per directory, including its trigger, loop, inputs, and outputs.
- Reference: `setup.sh` — installer loop and destination paths.
- Runtime: the user's selected vault and Claude Code environment; these do not live in this repository.

## Process
1. Read the relevant skill's `SKILL.md` and its referenced vault files, such as `agentic-os/runs/`.
2. Execute only the workflow and safe/risky rules defined by that skill.
3. Log the result to the skill's run-history path when its instructions require it.
4. `setup.sh` copies each `SKILL.md` to `~/.claude/skills/<name>/SKILL.md`.

## Outputs
- Seven installable `SKILL.md` files in this repository.
- Installed copies under `~/.claude/skills/<name>/` after `bash setup.sh [VAULT_DIR]`.

## Check
Run `bash -n setup.sh` and read each `skills/*/SKILL.md` to confirm the seven source packages and installer loop are present.
