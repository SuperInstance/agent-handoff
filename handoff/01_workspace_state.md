# 01 - Workspace State

*Last verified: 2026-07-16, ~16:30 UTC*

## Path
- `/home/ubuntu/.openclaw/workspace/` — the workspace root
- `/tmp/` — build artifacts, cloned repos for active work

## Top-level structure (high-level only)

### Configuration / Identity
- `AGENTS.md` — OpenClaw workspace conventions
- `SOUL.md` — agent personality
- `USER.md` — Casey's profile
- `MEMORY.md` — curated long-term memory (read this!)
- `TOOLS.md` — local tool notes
- `IDENTITY.md` — the agent's own identity (mostly blank, awaiting first conversation)
- `BOOTSTRAP_NEXT_GENERATION.md` — the baton protocol brief for the next generation

### Strategic docs
- `NEXT_HORIZONS.md` — what's next on the org roadmap
- `ARCHITECTURE.md` — system architecture overview
- `BIBLE.md` — foundational documents index
- `WHEEL.md` — wheel of improvements manifest
- `HANDOFF.md` — older handoff (2026-07-13, may have stale details)
- `NEXT_HORIZONS_DONE.md` or `FINISHED_NEXT_HORIZONS.md` — completed horizons

### Creative output
- `AI-Writings/` — ~100+ essays, fiction, poetry, manifestos
- `DIARIES/` — daily entries
- `IDEATION/` — 3 items (guanxi-db, hozho-framework, telos-type-system)
- `HERMES/` — 11 items

### Workspace state files
- `openclaw-workspace-state.json` — OpenClaw bootstrap timestamp
- `.openclaw/workspace-state.json` — alternative state file
- `pedigree/`, `data/` — organizational data

### Working directories (cloned repos)
- `conservation-enforcer/` — Python, v0.2.0 on PyPI
- `flux-core/` — Python FLUX VM
- `flux-policy-tester/` — Python
- `flux-policy-tester-rs/` — Rust
- `flux-visual-editor/` — browser-based FLUX editor (HTML)
- `othismos/` — Python constraint pressure library, v0.3.0, 122 tests
- `shepherds-console/` — Pi box for offline AI
- `lineage-tracker/` — fine-tune provenance
- `breed-registry/` — model selection
- `pedigree/` — lineage tracking
- `vetcheck/` — model health monitoring
- `plato-room-deployment-approval/`, `plato-room-security-audit/` — PLATO rooms
- `playground/`, `excavation_seed_pro/`, `_test_repos/` — scratch

### Build artifacts in /tmp/
- `/tmp/swarm-tminus-build/` — swarm-tminus git repo
- `/tmp/superinstance-tminus/` — Rust t-minus source
- `/tmp/tminus-ecosystem-review-build/` — ecosystem review repo
- `/tmp/baton-build/` — baton repo (handoff source)
- `/tmp/swarm-anchor-build/` — swarm-anchor repo

### Operational
- `handoff/` — this directory
- `lineage/` — AutoBaton store
- `memory/` — daily logs
- `readmes/`, `repo-docs/`, `docs/` — documentation indexes
- `secrets/`, `credential.md` — credential reference (DO NOT EXFILTRATE)
- `scripts/` — automation scripts
- `tests/` — meta-test suite
- `push-rs.sh` — Rust publish helper

## Disk usage (approximate)
- Workspace ~500MB-2GB depending on what's checked out
- /tmp clones ~5GB total
- Memory store in `.openclaw/`

## What's NOT in the workspace
- GitHub repos that haven't been cloned — search GitHub for `org:SuperInstance`
- Local `.git/` history that may differ from origin (push changes back!)
- Recent commit messages not yet in MEMORY.md

## Verifying state on first session

```bash
# Are the key files there?
ls /home/ubuntu/.openclaw/workspace/{MEMORY.md,BOOTSTRAP_NEXT_GENERATION.md,WHEEL.md,handoff/00_README.md}

# Are the credentials there?
ls -la /home/ubuntu/.pypirc /home/ubuntu/.openclaw/.deepinfra-key /home/ubuntu/.openclaw/.crates-token /home/ubuntu/.openclaw/.npm-token

# What repos are cloned?
ls /home/ubuntu/.openclaw/workspace/ | grep -v -E "^(AI-Writings|DIARIES|IDEATION|HERMES|memory|lineage|handoff|docs|secrets|scripts|tests|readmes|repo-docs|pedigree|data|playground|excavation_seed_pro|_test_repos|\\..*)" | head -50

# What build artifacts exist?
ls /tmp/ | head -30

# Recent daily logs?
ls -t /home/ubuntu/.openclaw/workspace/memory/ | head -5
```

If the structure doesn't match, you've inherited a different workspace state. Read HANDOFF.md and ask Casey.