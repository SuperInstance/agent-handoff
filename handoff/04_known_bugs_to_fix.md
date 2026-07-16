# 04 - Known Bugs to Fix

*A consolidated list of bugs found but not yet fixed. The previous generation spent considerable audit time here. Use this as your starting point.*

## othismos — 5-7 Critical Bugs (HIGH PRIORITY)

Source: Two beta-test code reviews (OpenCode + GLM-5.2) on the v0.3.0 codebase.

### CRITICAL #1: l2_constraint broadcasts wrong for 2-D theta
- **File:** `othismos/constraints.py` (or similar)
- **Bug:** Default `center=np.zeros(1)` broadcasts wrong when `theta.shape = (n, d)` with d > 1
- **Fix:** Default to `center=np.zeros(theta.shape[-1])` or compute from theta dynamically
- **Reviewers:** Both OpenCode and GLM-5.2 caught this

### CRITICAL #2: PhaseClassifier `or` instead of `is None`
- **File:** `othismos/phase.py` (or similar)
- **Bug:** `if x or threshold is None:` — uses `or` instead of `is None`. Means `crisis_threshold=0.0` is silently ignored (treated as falsy)
- **Fix:** `if x is None or threshold is None:` (correct precedence) — better yet, use explicit `is None` checks
- **Reviewers:** Both caught this

### CRITICAL #3: save_history JSON serialization
- **File:** `othismos/storage.py` or `othismos/observatory.py`
- **Bug:** `json.dumps()` fails on `np.int64` and `np.float64` types
- **Fix:** Cast to native Python types before serialization, or use `default=` callback that converts numpy scalars
- **Reviewers:** OpenCode caught this

### CRITICAL #4: Reef.tick() mutates dict during iteration
- **File:** `othismos/reef.py` (or similar)
- **Bug:** `for k, v in self._deposits.items(): self._deposits[k] = ...` raises RuntimeError on large reefs
- **Fix:** Iterate over a copy (`list(self._deposits.items())`) or use a different update pattern
- **Reviewers:** OpenCode caught this

### CRITICAL #5: OthismosTorchCallback.post_step doesn't write back
- **File:** `othismos/integrations/torch.py`
- **Bug:** Computes constrained parameters but never writes them back to the model — effectively observatory only, undocumented
- **Fix:** Either write back with `model.parameters()` mutation (with proper no_grad context) OR clearly document as observatory-only and don't pretend to constrain
- **Reviewers:** GLM-5.2 caught this

### CRITICAL #6: Pressure gauge stores full numpy copies
- **File:** `othismos/gauge.py` or `othismos/observatory.py`
- **Bug:** Stores full numpy arrays per step — OOMs on models > ~1B params
- **Fix:** Store only summary stats (mean, max, percentiles) or use reservoir sampling
- **Reviewers:** Both caught this

### CRITICAL #7: __init__.py import mismatch
- **File:** `othismos/__init__.py`
- **Bug:** Exports `Othismos` but the actual class is named `OthismosEngine` — `from othismos import Othismos` raises ImportError
- **Fix:** Either rename the class to `Othismos` or update __init__.py exports
- **Reviewers:** Both caught this

### MEDIUM #8: Sequential constraint application
- **Bug:** Each constraint reads stale pressure from previous step — no inter-constraint learning
- **Fix:** Apply constraints in a fixed-point iteration; recompute pressure after each constraint

### MEDIUM #9: torch optional dep untested
- **Bug:** No CI run without torch installed, so the integration breaks for users who don't have torch
- **Fix:** Add a CI matrix that excludes torch; gate torch imports behind try/except

### MEDIUM #10: README references docs that don't exist
- **Bug:** README links to docs/ files that weren't written
- **Fix:** Either write the docs or remove the links

---

## swarm-tminus — ALREADY FIXED (do not re-fix)

For reference, these were fixed in v0.2.1 / v0.2.2:

- BUG #1 HIGH `context.py`: room tags over-closed → refactored `_build_tiles_xml()` with inline `<room>DOMAIN</room>` headers
- BUG #2 MED `context.py`: source field lost during truncation → shared builder
- BUG #3 LOW `context.py`: inconsistent indentation
- BUG #4 HIGH `deadlines.py`: `_index` stale after `root.add_child()` → lazy DFS walk
- BUG #5 MED `campaign.py`: `add_edge` accepted cyclic edges → atomic cycle detection
- BUG #7 (deferred blocks FIRE): CONFIRMED real port bug → fixed in `events.py:tick()` (check quorum first, matches upstream `t-minus/src/engine.rs:188-208`)
- BUG #6 (cron AND vs OR): RECLASSIFIED as DOC #4 — upstream Rust uses same AND semantics, faithful port

---

## conservation-enforcer — AUDIT NOT YET DONE

The parent queued this but didn't get to it. The audit doc `AUDIT_v0.2.0.md` does not exist yet. Start from scratch.

Suggested approach:
1. Read all source files in `src/`
2. Read all tests in `tests/`
3. Run tests with pytest
4. Look for: integer overflow, edge cases (empty inputs, max values), race conditions, undocumented assumptions, broken error handling
5. Check the 3 `.flx` policy files for parsing bugs
6. Check the 2 example scripts (`demo.py`, `openai_integration.py`) for stale API usage

---

## flux-core, flux-policy-tester, shepherds-console, lineage-tracker, breed-registry, pedigree, vetcheck — UNKNOWN

These have been built but not recently audited. May have bugs. Run the test suite first; if green, do a quick source review.

---

## Bug-finding methodology (worth preserving)

The previous generation found 6 bugs in swarm-tminus in ~15 minutes by:

1. **Reading the source first**, not just running tests
2. **Cross-referencing with the upstream Rust source** for ports (always check fidelity)
3. **Looking at edge cases the tests didn't cover**: empty lists, max values, single-element cases, unicode, very large inputs
4. **Checking README claims against actual code** — README often promises behavior the code doesn't have
5. **Tracing control flow** in functions that mutate shared state
6. **Trusting nothing**: even 294 passing tests didn't catch 4 real bugs

The full audit report for swarm-tminus is at `/tmp/swarm-tminus-build/AUDIT_v0.2.0.md`. Read it as a model.