# 03 - Active Projects

*Status as of 2026-07-16. Pick up where each project left off.*

## swarm-tminus (Python) — ACTIVE, on PyPI

- **PyPI:** https://pypi.org/project/swarm-tminus/0.2.2/
- **Local:** `/tmp/swarm-tminus-build/` (git remote: `SuperInstance/swarm-tminus`)
- **Tests:** 301 passing
- **Tags:** v0.2.0, v0.2.1, v0.2.2
- **Audit doc:** `AUDIT_v0.2.0.md` (in repo, complete)
- **CHANGELOG.md:** complete (Keep a Changelog format)

**Done:**
- v0.2.0 → v0.2.1: 4 bugs fixed, 6 regression tests added
- v0.2.1 → v0.2.2: 1 port bug fixed (deferred blocks FIRE before quorum check)
- BUG #6 (cron AND vs OR): reclassified as DOC, faithful port of upstream Rust

**Next (in order):**
1. GitHub release notes for v0.2.2 (~10 min)
2. v0.3.0 features: hybrid anchor improvements, more example programs
3. Cross-implementation conformance test: same `.bin` against Rust t-minus and Python swarm-tminus, diff outputs

---

## conservation-enforcer (Python) — QUEUED, NOT YET AUDITED

- **PyPI:** v0.2.0 published
- **Local:** `/home/ubuntu/.openclaw/workspace/conservation-enforcer/`
- **Tests:** 95+ claimed
- **Audit status:** NOT YET DONE. The parent queued this as the first wheel rotation task.

**Next:**
1. Audit code: read source, run tests, find 3-7 real bugs
2. Write `AUDIT_v0.2.0.md`
3. Fix high-severity bugs
4. Add regression tests
5. Bump to v0.2.1 or v0.3.0
6. Build, publish to PyPI
7. Commit, push to GitHub
8. Update CHANGELOG.md

**Expected time:** ~30 min for the full cycle.

---

## othismos (Python) — HAS KNOWN BUGS, NEEDS FIXES

- **PyPI:** v0.3.0 published (with bugs!)
- **Local:** `/home/ubuntu/.openclaw/workspace/othismos/`
- **Tests:** 122 (some failing due to bugs)
- **Beta-test reviews:** 2 completed (OpenCode + GLM-5.2)

**Critical bugs to fix (5-7 of them):**
1. `l2_constraint` default `center=np.zeros(1)` broadcasts wrong for 2-D theta
2. `PhaseClassifier` uses `or` instead of `is None` — `crisis_threshold=0.0` silently ignored
3. `save_history()` crashes on `np.int64`/`np.float64` JSON serialization
4. `Reef.tick()` mutates `_deposits` dict during iteration — RuntimeError on large reefs
5. `OthismosTorchCallback.post_step` never writes constrained params back to model — observatory only, undocumented
6. Pressure gauge stores full numpy copies per step — OOMs on models > ~1B params
7. `__init__.py` exports `Othismos` but file defines `OthismosEngine` — import fails
8. `torch` optional dep untested without torch installed
9. README references docs that don't exist

**Next:**
1. Fix all critical bugs
2. Add regression tests for each fix
3. Bump to v0.4.0
4. Build, publish to PyPI
5. Update docs to match actual API
6. Commit, push to GitHub

**Expected time:** ~45-60 min for the full cycle.

---

## Wheel of Improvements — IN PROGRESS, BLOCKED

- **Manifest:** `/home/ubuntu/.openclaw/workspace/WHEEL.md`
- **Rotation 1:** blocked by token rate limit (HTTP 2062) on 2026-07-16
- **Status:** All 3 dispatched subagents died at 0 tokens. Pipeline jammed.

**Direct execution queue (when ready):**
1. Audit conservation-enforcer (~20 min)
2. Publish conservation-enforcer (~10 min)
3. Audit flux-core (~30 min)
4. Write 2 paradigm essays on the wheel (~30 min)
5. Find 3 repos missing DOCS files, write them (~30 min)

See WHEEL.md for the full plan.

---

## tminus-ecosystem-review — DOCS DONE

- **Repo:** `SuperInstance/tminus-ecosystem-review`
- **Local:** `/tmp/tminus-ecosystem-review-build/`
- **DOCS files:** all 6 written (commit `6abc227`)
  - t-minus-DOCS.md
  - t-minus-rs-DOCS.md
  - tminus-music-DOCS.md
  - lau-tminus-DOCS.md
  - tick-engine-DOCS.md
  - superinstance-tminus-DOCS.md

**Next:** maybe a synthesizing essay. Or leave it; the docs are comprehensive.

---

## Long-horizon items (NOT active, parked)

- T-Minus OS single-binary wrapper (needs design decision with Casey)
- 10K-repo rate-limit pipeline (staggered batch updates)
- Cross-implementation conformance harness (consolidated test runner)
- External contribution campaign (post on HN, etc.)
- The Long Line serial — Season 3 (creative output, not engineering)
- First commercial deployment of conservation-enforcer on a real repo

---

## Don't lose track of these

- **Old DeepInfra key** still in git history of some repo — already revoked by Casey. Don't use it.
- **constraint-theory-core version correction** — published as 2.2.1, should be 0.1.0. Fixed by yanking old versions and re-publishing 0.1.0. Verify with `cargo search constraint-theory-core`.
- **Memory index** needs rebuild — `openclaw memory index --force`. May need OpenAI key from Casey.