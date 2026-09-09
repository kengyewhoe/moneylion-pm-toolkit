---
name: personalization
description: >-
  Designs data-driven personalization for a product surface using the data signals
  you actually have. Use when a PM says "personalize the feed", "personalize
  notifications", "improve ranking", "recommendation strategy", "tailor the
  experience", "segment users", "which signals should we use", "cold start", or
  "personalization experiment plan". Returns a personalization strategy, signal-to-action
  mapping, data requirements, an implementation approach, and an experiment plan.
  Interactive: asks a few questions at a time, suggests available signals, and waits.
---

# Personalization Design

**Purpose:** Turn available data signals into a concrete personalization strategy and experiment plan for one product surface.

## Step 0 — Load context (optional, non-blocking)
Check `./context/` and read only what helps: `data-assets.md`, `product-context.md`. If a file is missing, proceed without it and note the gap. Never block. State which files you actually used.

## Step 1 — Frame the problem (ask, then wait)
Ask 2–3 questions at a time. Do not fabricate signals or goals.

1. **What surface/experience are you personalizing?** (feed, ranking, notifications, search, home, offers, etc.)
2. **What data signals are available?** — if `data-assets.md` is present, suggest a shortlist from it and ask the user to confirm/add. Otherwise ask them to list signals.
3. **What's the goal?** (conversion, engagement, retention, or revenue — pick the primary one)

Wait for answers before continuing.

## Step 2 — Choose lenses (2–3)
Recommend a default set by goal; allow override.

| Goal | Recommended lenses |
|---|---|
| Conversion | Signal-to-action mapping · Segmentation · Cold-start |
| Engagement | Segmentation · Signal-to-action mapping · Cold-start |
| Retention | Segmentation · Signal-to-action mapping · Privacy |
| Revenue | Signal-to-action mapping · Segmentation · Privacy |

## Step 3 — Run the analysis
Produce per-lens output. Do not invent signals the user didn't confirm.

- **Segmentation approach** — how to group users (rules, behavioral clusters, or model-based), and why that granularity fits the goal.
- **Signal-to-action mapping** — for each available signal, what it predicts and what the surface should do differently.
- **Cold-start problem** — what to show new users / new items with no history; fallback and ramp strategy.
- **Privacy considerations** — consent, sensitivity of signals, data minimization, and what to avoid inferring.

### Signal-to-action table
| Signal | What it indicates | Action on the surface | Data needed |
|---|---|---|---|

### Per-lens output + synthesis
Give a short read per lens, then a **convergence / divergence** note: where the lenses point the same way and where a signal is strong but privacy or cold-start limits its use.

## Step 4 — Output
Assemble:

1. **Personalization strategy** — segmentation + the core signal-to-action logic.
2. **Data requirements** — signals needed, freshness, and any gaps to close.
3. **Implementation approach** — start with rules/heuristics, graduate to a model where volume justifies it; note the fallback for cold-start.
4. **Experiment plan** — hypothesis, control vs. variant, primary metric + guardrails, minimum audience, and the win condition. Frame as: test cheaply first, scale if it wins.

## Step 5 — Assumptions & Confidence
End with an **Assumptions & Confidence** section: each material assumption (especially about signal availability/quality) tagged **High / Medium / Low**, plus an overall tag.

## Step 6 — Save & share
Save the full output to `outputs/personalization_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing) and tell the user the exact path. If an Atlassian MCP is present, offer (do not force) to push to Confluence or create a Jira issue.
