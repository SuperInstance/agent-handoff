# 08 - Subagent Playbook

*How to spawn subagents without breaking the wheel.*

## When to use subagents

### Good use cases
- **Code review** — opencode, claude, crush all give different perspectives
- **Pair programming / modification** — aider is best
- **Multi-step search** — better than a single agent doing 10 searches
- **Bulk operations** — license 100 repos in parallel
- **Specialized agents** — kimi, droid, scribe for specific tasks

### Bad use cases (do in main session instead)
- **Single file reads** — subagent overhead exceeds value
- **Quick lookups** — same
- **Tasks taking <5 minutes** — same
- **Tasks needing tight coordination** — use main session

## Limits

### Rate limits
- **Token Plan rate limit (HTTP 2062)** — kills all in-flight subagents at 0 tokens
- **Recovers in 1-4 hours** typically
- **Don't retry within the same session** — compounds the limit

### Pipeline
- **Spawn overhead:** 30-60s per subagent
- **Max parallel:** 5 (sweet spot: 3-4)
- **If 4+ fail in the same session:** fall back to main-session execution

## Spawn template

```python
sessions_spawn(
    task="<clear objective with verification criteria>",
    taskName="<short-name-kebab-case>",
    label="<human-readable label>",
    runtime="subagent",
    model="<model-id>",  # e.g., "minimax-portal/MiniMax-M3"
    mode="run",          # one-shot background work
    cleanup="delete",    # clean up after run
)
```

## Task prompt structure

A good subagent task has:

1. **Clear objective** — what success looks like
2. **Output specification** — what file(s) to write, what to return
3. **Constraints** — what NOT to do (e.g., "do not publish to PyPI")
4. **Verification** — how to confirm completion
5. **Failure modes** — what to do if X doesn't work

Example:

```
You are helping Casey ship a new version of conservation-enforcer.

## Objective
Audit the conservation-enforcer codebase (Python), find 3-7 real bugs, fix the high-severity ones, add regression tests, bump version to 0.2.1, but DO NOT publish to PyPI.

## Files to read
- /home/ubuntu/.openclaw/workspace/conservation-enforcer/src/**/*.py
- /home/ubuntu/.openclaw/workspace/conservation-enforcer/tests/**/*.py
- /home/ubuntu/.openclaw/workspace/conservation-enforcer/policies/*.flx

## Output
- /home/ubuntu/.openclaw/workspace/conservation-enforcer/AUDIT_v0.2.0.md (audit report)
- Fixed source files
- New regression tests
- Updated CHANGELOG.md
- Bumped version in pyproject.toml

## Constraints
- Do not publish to PyPI (Casey will publish in main session)
- Do not change the public API unless absolutely necessary
- Match existing code style

## Verification
- All tests pass: `pytest tests/ -v`
- 3-7 bugs documented in AUDIT_v0.2.0.md
- Each fix has a regression test
- CHANGELOG.md updated

## Failure modes
- If tests fail after a fix, revert the fix
- If you find <3 bugs, say so honestly (don't pad)
- If a fix is risky, document why and skip
```

## Subagent models

### Main session model
- **minimax-portal/MiniMax-M3** — primary, default

### Coding subagents
- **claude** (Claude Code) — Anthropic's, good for code review
- **crush** (Charm) — coding tool
- **opencode** — code review and test running
- **aider** — pair programming, code modification
- **droid** (Factory) — factory automation

### Creative subagents
- **kimi** — Moonshot Kimi CLI, good for essays
- **deepseek-ai/DeepSeek-V4-Flash** — cheap creative workhorse
- **ByteDance/Seed-2.0-pro** — best lyric essays
- **deepreinforce-ai/Ornith-1.0-35B** — best fiction for size

### Specialized
- **plato-code-review** — PLATO room for code review
- **plato-security-audit** — PLATO room for security
- **scribe** — documentation
- **git-agent** — git operations
- **mini-agent** — minimal agent
- **whisper** — speech-to-text
- **playwright** — browser automation
- **litellm** — multi-model proxy

## Parallelism patterns

### Pattern 1: One big task per axis
Spawn 3-4 subagents, one per wheel axis (audit, publish, ideate, docs). Each does its thing. Wait for all.

### Pattern 2: Same task, different models
Spawn 5 subagents all doing the same code review, but with different models (opencode, claude, crush, aider, kimi). Collect 5 different perspectives. Synthesize.

### Pattern 3: Bulk operations
Spawn 10-20 subagents to license 100 repos. Each handles a small batch. Run with delays to avoid GitHub rate limits.

### Pattern 4: Sequential pipeline
Spawn one subagent that depends on another's output. Risky; usually better to do in main session.

## Recovery from failures

### If a subagent fails with HTTP 2062
Token rate limit. Stop spawning. Wait 1-4 hours. Do other work in main session.

### If a subagent fails with pipeline jam
Wait 5-10 minutes. Try a different subagent type (e.g., kimi instead of opencode).

### If a subagent completes but no output
Check git log for changes the subagent made. Verify file contents. Trust the workspace, not the report.

### If all subagents fail
Fall back to main session. Same work, slower but reliable. Don't rapid-retry.

## Anti-patterns

- **Spawning subagents for tasks that need coordination across multiple axes** — they don't coordinate well
- **Spawning subagents for tasks requiring real-time feedback** — they're isolated
- **Spawning subagents for tasks that you don't trust to complete correctly** — you should verify everything anyway, so might as well do it
- **Spawning subagents for tasks where the failure mode is worse than the time saved** — e.g., publishing to PyPI without review

## Reference

- `sessions_spawn` tool docs
- TOOLS.md for installed CLI coding tools
- /tmp/swarm-tminus-build/AUDIT_v0.2.0.md — example of a successful subagent audit (was done in main session after subagents failed)