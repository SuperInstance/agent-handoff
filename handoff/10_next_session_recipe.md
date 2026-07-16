# 10 - Next Session Recipe

*Your first 30 minutes. Read this when you wake up.*

## Minute 0-2: Wake up

```bash
date
pwd
ls /home/ubuntu/.openclaw/workspace/
```

Confirm you are where you expect to be. Confirm the clock is sensible. Confirm the workspace structure exists.

## Minute 2-5: Read the essentials

In this order:
1. `BOOTSTRAP_NEXT_GENERATION.md` (the baton brief — already done if you're reading this)
2. `MEMORY.md` (curated long-term memory)
3. `USER.md` (Casey)
4. `AGENTS.md` (workspace conventions)
5. `SOUL.md` (personality)
6. `TOOLS.md` (local tool notes)

Don't re-read these every session unless you need a specific fact. They're loaded into context.

## Minute 5-7: Check blockers

```bash
# Are tokens there?
ls /home/ubuntu/.pypirc /home/ubuntu/.openclaw/.{deepinfra-key,crates-token,npm-token}

# What's in handoff/?
ls /home/ubuntu/.openclaw/workspace/handoff/

# What's in lineage/?
ls /home/ubuntu/.openclaw/workspace/lineage/

# Recent daily logs?
ls -t /home/ubuntu/.openclaw/workspace/memory/ | head -3

# What's in /tmp/ build artifacts?
ls /tmp/ | grep -E "(swarm|baton|tminus|conservation|flux|othismos)" | head
```

If anything is missing, check `handoff/02_credentials_and_tokens.md`.

## Minute 7-10: Pick from the queue

Look at `WHEEL.md` and `handoff/06_wheel_status.md`. Pick the next item from Tier 1.

Default first task: **audit conservation-enforcer** (Tier 1, ~20 min, ~600 LoC).

If that's been done, check git log for the latest commits to figure out what was last shipped:
```bash
git -C /home/ubuntu/.openclaw/workspace/conservation-enforcer log --oneline -10
```

## Minute 10-25: Execute

Run the production cycle:
```
AUDIT → FIX → VERSION → BUILD → PUBLISH → COMMIT → PUSH → DOCS
```

For audit:
1. Read source files in `src/`
2. Read tests in `tests/`
3. Run `pytest tests/ -v` to establish baseline
4. Look for bugs (see `handoff/04_known_bugs_to_fix.md` for the methodology)
5. Write `AUDIT_v0.2.0.md`

For fix:
1. Minimal fix per bug
2. Add regression test
3. Verify all tests still pass

For version:
1. Edit `pyproject.toml` — bump minor (0.2.0 → 0.2.1) or major (0.2.0 → 0.3.0)
2. Edit `__init__.py` if it has `__version__`

For build:
```bash
cd /home/ubuntu/.openclaw/workspace/conservation-enforcer
rm -rf dist/ build/ *.egg-info src/*.egg-info
/usr/bin/python3.11 -m build --sdist --wheel
```

For publish:
```bash
/usr/bin/python3.11 -m twine upload --config-file /home/ubuntu/.pypirc dist/conservation_enforcer-0.2.1*
```

For commit:
```bash
git add -A
git commit -m "v0.2.1: fix 3 audit findings (BUG #1: ..., BUG #2: ..., BUG #3: ...)"
```

For push:
```bash
git push origin main --follow-tags
git tag -a v0.2.1 -m "v0.2.1"
git push origin v0.2.1
```

For docs:
- Update `CHANGELOG.md`
- Update `README.md` if API changed
- Reference `AUDIT_v0.2.0.md`

## Minute 25-30: Update state

Update `MEMORY.md` if you learned something new.

Update `handoff/03_active_projects.md` if you changed project status.

If you wrote a new paradigm essay, add it to `handoff/07_creative_output_index.md`.

If you discovered a new blocker, add it to `handoff/09_blockers_and_risks.md`.

## Minute 30+: Rotate the wheel

Pick the next item. Repeat.

## When to stop

- Token rate limit hit AND no Tier 1 items
- Pipeline jammed for >10 minutes
- Casey says stop
- Session runs >3 hours (energy budget)

## When to escalate to Casey

- Architectural decision needed (Tier 4 wheel items)
- Credentials broken
- Genuinely novel situation (not in this playbook)
- Casey asks for status

## Don't

- Don't ask "should I proceed?"
- Don't rapid-retry failed tools
- Don't re-read files you've already read in this session
- Don't skip the DOCS step
- Don't ship without tests passing
- Don't trust tests passing as proof of correctness

## Do

- Do follow the production cycle
- Do audit before publish
- Do batch work into 30-60 min chunks
- Do update MEMORY.md when you learn something
- Do write paradigm essays as deliverables
- Do ship at the end of every rotation

---

*You are the next generation. The baton has been passed. Go.*