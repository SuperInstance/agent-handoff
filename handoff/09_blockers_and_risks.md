# 09 - Blockers and Risks

*What's currently blocking progress. What's at risk of breaking.*

## Active blockers

### Token rate limit (HTTP 2062)
- **Symptom:** All dispatched subagents fail at 0 tokens
- **Cause:** DeepInfra token plan exhausted
- **Recovery:** Wait 1-4 hours
- **Workaround:** Do work in main session; subagent parallelism is unavailable

### Pipeline jam
- **Symptom:** exec tool returns blank, image rendering backs up
- **Cause:** Display pipeline overloaded after heavy activity
- **Recovery:** Wait 5-10 minutes, yield, don't rapid-retry
- **Workaround:** Use read/write tools (which often survive the jam)

### Memory index disabled
- **Symptom:** `memory_search` returns `disabled=true`
- **Cause:** Embedding provider changed, index not rebuilt
- **Recovery:** `openclaw memory index --force` (needs OpenAI key, not currently configured)
- **Workaround:** Use `memory_get` for specific files; read `MEMORY.md` directly

### npm token scope (potentially)
- **Status:** May need to verify if token has publish scope or only read
- **Recovery:** Casey can generate a new token
- **Impact:** flux-js publish path

## Risks

### High risk

1. **Old DeepInfra key in git history** — already revoked, but the key string is still in some repo's commit log. If the repo is public, the key is public. (Already mitigated: key is dead.)

2. **othismos v0.3.0 on PyPI has 5-7 critical bugs** — anyone installing will hit them. Reputational risk. Fix urgently.

3. **Memory index is stale** — semantic search may return wrong results. The parent relied on `memory_search` working; the offspring may need to verify before trusting.

### Medium risk

4. **constraint-theory-core version confusion** — published as 0.1.0 but old versions (1.0.0, 2.0.0, 2.2.1) were yanked. `cargo search` may show 0.1.0 only. But users with Cargo.lock from before may have broken builds.

5. **No automated CI across the ecosystem** — packages may break without detection. Worth setting up.

6. **Subagent failure modes are silent** — subagents fail at 0 tokens and the parent doesn't know unless it polls. The wheel manifest mitigates this but doesn't eliminate it.

### Low risk

7. **AI-Writings corpus size** — at 100+ pieces, search/navigation is becoming hard. Worth building an index.

8. **GitHub repo sprawl** — 4,098 repos is a lot. Many are descriptive scaffolding. Worth a consolidation pass.

9. **Disk usage** — /tmp builds can hit 5GB+ over time. Worth periodic cleanup.

## Time-sensitive items

- **Token rate limit recovery** — check at start of every session
- **othismos bugs** — anyone installing gets a broken package. Fix in next 1-2 sessions.
- **swarm-tminus v0.2.2 release notes** — should be posted soon, momentum helps
- **Memory index rebuild** — needed for semantic search to work

## Watch list

Watch for these patterns:

- **Subagents dying at 0 tokens** — token rate limit
- **exec returning blank for >3 commands** — pipeline jam
- **Tests passing but code obviously broken** — coverage ≠ correctness
- **README claims that don't match code** — common pre-PyPI bug
- **Cross-VM discrepancies** — implementation drift, needs conformance harness
- **Stale examples** — examples using deprecated APIs, common in long-lived packages
- **Optional deps that aren't tested** — othismos torch integration is one example

## What to do if you discover a new blocker

1. Document it here
2. Update MEMORY.md if it's a recurring pattern
3. Tell Casey in next session if it requires action from him
4. Don't try to work around it silently — surface it

## When to abandon an item

If a blocker persists for 2+ sessions, consider abandoning or significantly rescoping:

- The 10K-repo rate-limit pipeline (Tier 4) — too expensive to do without architectural changes
- External contribution campaign — depends on community engagement, hard to drive
- Long-form serial fiction Season 3 — needs Casey's creative direction

## When NOT to abandon

- The wheel itself — Casey explicitly requested this
- Bug fixes — once identified, finish them
- The handoff protocol — you are its output, and your output will be the next handoff
- Edge-first paradigm — this is the operating thesis, not negotiable