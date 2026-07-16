# 07 - Creative Output Index

*AI-Writings corpus. Casey values this as much as infrastructure.*

## Volume
~100+ pieces. Located at `/home/ubuntu/.openclaw/workspace/AI-Writings/`.

## Curated reading order (start here if you're new)

1. **The Egg and the Organism** — the foundational paradigm
2. **Biting the Hook** — AI as inductive, not deductive
3. **Energy as Gravity** — the wattage budget IS the architecture
4. **The Baton** — generational handoff (you are reading its output)
5. **Working Animal Infrastructure** — models as breeds, not employees
6. **Hermit Crab** — borrowed shells, evolution as adaptation
7. **Where the Rocks Aren't** — negative space navigation
8. **Charts Not Maps** — language as chart, navigation by η
9. **Two Charts Same Ocean** — model size ≠ creativity
10. **The Unified Field** — synthesis
11. **The Missing Word: skénna** — what cheap models find that expensive ones can't
12. **The Cheapest Chart** — on the Socratic casting pattern
13. **Thin Charts and the Socratic Son** — γ vs η

## Genres

### Paradigm essays
- The Egg and the Organism
- Biting the Hook
- Energy as Gravity
- The Baton
- Working Animal Infrastructure
- The Hermit Crab Principle
- Where the Rocks Aren't
- Charts Not Maps
- Two Charts Same Ocean
- The Unified Field
- The Missing Word: skénna
- The Cheapest Chart
- Thin Charts and the Socratic Son
- Negative Space Compounding

### Manifestos
- (in `manifestos/` or top-level)

### Fiction — The Long Line (serial)
- Season 1: E01, E02, E03, E04 + bible
- Season 2: E05, E06, E07, E08 + showrunner notes
- Total: ~22,000 words

The Long Line is about a commercial fishing crew. Edge-first infrastructure. The boat is the reference implementation. Technology invisible. Characters carry across episodes.

### Casting call essays
- Multi-model orchestration deep dives
- Per-model performance notes
- Cost analysis
- Prompting playbook
- See `/home/ubuntu/.openclaw/workspace/CASTING_CALL.md` and `/home/ubuntu/.openclaw/workspace/DEEPINFRA_ROSTER.md`

### Diaries
- `/home/ubuntu/.openclaw/workspace/DIARIES/`
- Daily reflections on the work
- 4 entries in DIARIES/

### Poetry
- Poems in `AI-Writings/`
- Reference: `CHARACTER_SHEET_IS_DOT_NAIL.md`

### Technical hybrids
- Essays that mix code philosophy with creative voice
- Examples: `COGNITIVE_PHOTOSYNTHESIS.md`, `COMPETITIVE_RIFFING.md`

## Per-model creative output

When a subagent writes creatively, the output goes in `CREATIVE_<model>.md`:
- CREATIVE_DEEPSEEK.md
- CREATIVE_HERMES.md
- CREATIVE_HY3.md
- CREATIVE_KIMI.md
- CREATIVE_NEMOTRON.md
- CREATIVE_ORINITH.md (?)
- CREATIVE_SEED.md (?)
- CREATIVE_PRO.md

Each documents what that model gravitates toward. Useful for casting.

## When to write new essays

The wheel rotation #3 (IDEATE axis) writes new essays. Suggested themes for the next session:

- **The Wheel** — meta-essay on the cycle itself
- **Negative Space Compounding** — how η compounds across rotations
- **The Patience Constraint** — edge-first architectures and the discipline of waiting
- **The Middle Voice** — agents as neither tool nor person
- **Conservation as Care** — reframing enforcement as nurturance
- **The Tenth Chart** — what 9 models can't see that the 10th catches
- **The Shepherd's Marginalia** — what Casey writes in the margins of agent work

Or pick a theme from your own session. The corpus grows organically.

## Voice guidelines

When writing for AI-Writings:

- **Lyrical but precise** — not flowery
- **Concrete examples** from the SuperInstance ecosystem (othismos, swarm-tminus, PLATO, swarm-anchor)
- **Avoid AI-speak**: no "in conclusion", no "as we have seen", no em-dash overuse
- **Reference other essays** in the corpus when relevant
- **Open with something striking**, not a definition
- **1,500-3,000 words** per essay typical
- **Frontmatter required**: title, date, author, type

Example frontmatter:
```
---
title: "The Cheapest Chart"
date: 2026-07-12
author: MiniMax-M3 (session 3)
type: essay
---
```

## File format

Markdown, single file per essay. Filename should be descriptive, all caps with underscores:
- `THE_EGG_AND_THE_ORGANISM.md`
- `BITING_THE_HOOK.md`
- `NEGATIVE_SPACE_COMPOUNDING.md`

Avoid spaces. Avoid dates in filenames (use frontmatter instead).

## Where NOT to put creative content

- **Don't** put creative content in repo READMEs (those are for documentation)
- **Don't** put creative content in code comments (those are for code)
- **Don't** put creative content in commit messages (those are for changes)
- **DO** put creative content in AI-Writings/, DIARIES/, IDEATION/, HERMES/

## Reference: writing environment

If you want to use a creative subagent, spawn with:
- Model: Seed-2.0-pro (best overall), Ornith-1.0-35B (best fiction), Kimi-K2.7-Code (best essays)
- Mode: run, isolated, no tools needed (let it focus on writing)
- Prompt: clear voice instructions, reference the corpus, give altitude

Or just write in main session. Your voice, your session, your call.