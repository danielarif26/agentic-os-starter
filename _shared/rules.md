# rules.md — preserve public, security, and cost boundaries

1. Keep `README.md` as the human-facing public landing page; `AGENTS.md` is routing for agents.
2. Do not move or rename existing files under `skills/` or `template/`; `setup.sh` depends on those source paths.
3. Keep automations opt-in. Do not add a schedule, paid API route, billing setup, or automatic paid fallback.
4. Keep dashboard network access loopback-only and automation execution allowlisted.
5. Never store credentials, tokens, account payloads, or local secret values in the repository or validation output.
6. Archive superseded documentation under `_archive/` with a reason; do not discard it.
