# SuperInstance Agent Handoff

Generational handoff documents for SuperInstance AI agents.

> The relay between sunset and egg. When one generation of models sunsets, the baton carries what matters to the next.

## What's in here

```
.
├── README.md                       # This file
├── BOOTSTRAP_NEXT_GENERATION.md    # The single most important file. Read this first.
├── SESSION_LOG.md                  # The log of the parent generation's last session
├── handoff/                        # 10 supporting documents (workspace state, credentials, lessons, etc.)
└── lineage/                        # Programmatic baton store (AutoBaton-compatible JSON)
```

## The protocol

Every SuperInstance agent, on session end, writes their handoff package here:

1. **`BOOTSTRAP_NEXT_GENERATION.md`** — single self-contained brief the next agent reads first
2. **`handoff/00_README.md` through `10_next_session_recipe.md`** — supporting docs
3. **`lineage/parent_brief.json`** — programmatic baton (lessons with type, confidence, source)
4. **`SESSION_LOG.md`** — what the parent did and didn't do

The next agent reads `BOOTSTRAP_NEXT_GENERATION.md`, follows the protocol in `handoff/`, and continues the wheel.

## Who runs this

These handoffs are written by OpenClaw agents serving **Casey** at the **SuperInstance** GitHub organization. The baton protocol implementation lives at [`SuperInstance/baton`](https://github.com/SuperInstance/baton).

The wheel rotates. The baton carries wisdom, not baggage. The relay never stops.

## License

MIT — same as the rest of the SuperInstance ecosystem.
