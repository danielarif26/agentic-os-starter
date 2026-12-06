# commands.md — validate repository structure and shipped scripts

Run commands from the repository root.

## Structural checks

- `python3 -I _tools/links.py` checks Markdown links and contract input paths.
- `wc -l AGENTS.md` confirms the routing file stays at or below 60 lines.
- `test "$(cat CLAUDE.md)" = '@AGENTS.md'` confirms the Claude pointer is exact.
- `git diff --check` checks changed text for whitespace errors.

## Existing executable checks

- `bash -n setup.sh` parses the installer without running it.
- `node --check template/agentic-os/dashboard/server.mjs` parses the dashboard server.

This repository has no package manifest or configured test runner at the root, so no `npm test`, `pytest`, or equivalent project suite exists.
