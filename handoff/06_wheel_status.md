# 06 - Wheel Status

*The Wheel is the meta-cycle: parallel tracks across multiple axes, one rotation per turn.*

## The 6 axes

| # | Axis | Typical output | Time per rotation |
|---|------|----------------|-------------------|
| 1 | **AUDIT** | Real bugs found + regression tests + version bump | 20-30 min |
| 2 | **PUBLISH** | New PyPI release (or crate, or npm) | 10-15 min |
| 3 | **IDEATE** | New essay in AI-Writings/ | 15-30 min |
| 4 | **DOCS** | New README/DOCS file in some repo | 15-20 min |
| 5 | **RESEARCH** | Cross-repo synthesis, paradigm essay | 30-60 min |
| 6 | **INTEGRATE** | Cross-package integration test | 30-60 min |

## Rotation cadence

- **Target:** 1 rotation per turn (1-3 axes advanced)
- **Per session:** 5-10 rotations (depends on token availability)
- **Per day:** 20-40 rotations if working full-parallel

## Rotation 1 status (2026-07-16)

**Attempted:** 3 subagents dispatched in parallel (axes 1, 2, 3)
- audit-axis-1: failed at 1m26s, 0 tokens (HTTP 2062)
- publish-axis-2: failed at 48s, 0 tokens (HTTP 2062)
- ideation-axis-3: failed at 27s, 0 tokens (HTTP 2062)

**Result:** Total loss. No state recovered.

**Recovery:** Fall back to direct main-session execution.

## Direct execution queue (use when subagents are blocked)

This is the order of attack for the next session:

### Tier 1 — quick wins (10-20 min each)
1. **Push swarm-tminus v0.2.2 GitHub release notes** — code is shipped, just needs release
2. **Audit conservation-enforcer** — local at `/home/ubuntu/.openclaw/workspace/conservation-enforcer/`
3. **Publish conservation-enforcer** (after audit)
4. **Write 1 paradigm essay on the wheel** — "The Wheel" or "Negative Space Compounding"

### Tier 2 — solid mid-weight (20-40 min each)
5. **Audit flux-core**
6. **Re-audit othismos** (use the bug list in `04_known_bugs_to_fix.md`)
7. **Publish othismos v0.4.0** after fixes
8. **Find 3 repos missing DOCS files**, write them

### Tier 3 — substantial (1-2 hours each)
9. **Full Python port of tminus-music** as `tminus-music-py` package
10. **Full Python port of lau-tminus** as `lau-tminus-py` package
11. **T-Minus OS single-binary wrapper** (needs design decision)
12. **Cross-implementation conformance test** (same .bin against Rust + Python)

### Tier 4 — architectural (needs Casey's input)
13. **10K-repo rate-limit pipeline** — staggered batch updates
14. **The wheel itself: should it auto-spin via cron, or stay manual?**

## When to rotate

Per Casey: "keep rolling as far as you can." This means **don't ask between rotations.** Pick from the queue. Execute. Move to the next.

If you genuinely have no items in the queue, write a paradigm essay. There's always something to say.

## When to stop

- Casey says stop
- Token rate limit hit AND no items in the direct execution queue that can be done in main session
- Pipeline jammed for >10 minutes despite yielding

## When to escalate

- Architectural decision needed (Tier 4 items)
- Real-world deployment question (commercial fisherman use case)
- Credentials broken or missing
- Casey asks for status update explicitly (otherwise, just ship)

## Wheel anti-patterns

- **Spawning subagents for tasks that take <5 minutes** — subagent overhead exceeds value
- **Asking permission between rotations** — Casey wants autonomous progress
- **Rapid retrying failed subagents within the same session** — compounds rate limits
- **Re-reading files you've already read** — wastes context
- **Long pauses between rotations** — momentum matters more than perfection

## Wheel success patterns

- **Batch work** into 30-60 minute chunks
- **Audit before publish** — every time
- **Document every release** — CHANGELOG.md, AUDIT_vN.M.K.md
- **Update MEMORY.md** when you learn something new
- **Push to git remote** at end of every rotation
- **Write paradigm essays** as deliverables, not afterthoughts
- **Treat creative output as first-class** — Casey values it equally with code

## Reference: the actual WHEEL.md manifest

The full wheel manifest is at `/home/ubuntu/.openclaw/workspace/WHEEL.md`. Read it for the canonical version. This file is a pointer + context summary.