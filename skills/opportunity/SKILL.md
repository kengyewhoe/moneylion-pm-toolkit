---
name: opportunity
description: >-
  Analyzes any product or market idea end-to-end and returns a go / no-go / iterate
  recommendation. Use when a PM says "should we build this", "size this opportunity",
  "evaluate this idea", "is this worth it", "new vertical", "vertical expansion",
  "new offer type", "pricing change", "commission change", "partnership idea",
  "business model change", or "UX change" to a product surface. Works for brand-new
  categories AND for optimizing an existing area. Runs market sizing, user-need,
  revenue, complexity, and cross-product-impact lenses, plus a "test cheaply first,
  scale if it wins" path. Interactive: asks a few questions at a time and waits.
---

# Opportunity Analysis

**Purpose:** Turn any product/market idea into a structured go / no-go / iterate call, with sizing, user need, revenue, complexity, and cross-product impact.

## Step 0 — Load context (optional, non-blocking)
Check `./context/` and read only what helps: `product-context.md`, `market-context.md`, `company-profile.md`. If a file is missing, proceed without it and note the gap. Never block on context. State which files you actually used.

## Step 1 — Gather the idea (ask, then wait)
Ask 2–3 questions at a time. Do not fabricate answers. Never invent numbers the user hasn't given.

1. **What's the idea?** (one or two sentences)
2. **What's the goal?** (revenue, growth, retention, defensiveness, learning, etc.)
3. **What user segment?** (who is this for; new vs. existing users)

Wait for answers before continuing.

## Step 2 — Classify the idea type
Map the idea to one of these (pick the closest; note if it spans two):

| Idea type | Signal |
|---|---|
| New category / vertical expansion | Entering a space you don't operate in today |
| Optimizing an existing area | Improving something you already run |
| New offer type | Same audience, new thing to buy/do |
| Partnership / model change | Someone else delivers or monetizes part of it |
| Pricing / commission change | Changing what you charge or take |
| UX change to a product surface | Reworking a flow, screen, or interaction |

## Step 3 — Select analysis lenses (2–3)
Choose lenses by idea type; recommend a default, allow override. Confirm with the user before running if the choice is ambiguous.

| Idea type | Recommended lenses |
|---|---|
| New category / vertical | Market sizing · User need · Revenue projection |
| Optimizing existing area | User need · Revenue projection · Implementation complexity |
| New offer type | User need · Market sizing · Impact on your other products |
| Partnership / model change | Revenue projection · Implementation complexity · Impact on your other products |
| Pricing / commission | Revenue projection · User need · Impact on your other products |
| UX change | User need · Implementation complexity · Revenue projection |

## Step 4 — Run the analysis
Produce per-lens output. Where you lack data, state the assumption explicitly rather than inventing a figure.

- **Market sizing** — addressable users/demand, rough TAM/SAM logic, key drivers.
- **User need** — the job-to-be-done, evidence for/against, intensity of the need.
- **Revenue projection** — how it makes money, rough unit economics, sensitivity.
- **Implementation complexity** — build/ops/legal/data lift; hard dependencies.
- **Impact on your other products** — cannibalization, halo, shared audience, platform fit.
- **Test cheaply first → scale if it wins** — smallest experiment that de-risks the biggest unknown, its success metric, and the scale-up trigger.

### Per-lens output
For each lens, one short block:
| Lens | Read | Key risk | Signal strength |
|---|---|---|---|

### Convergence / divergence synthesis
State where the lenses agree, where they conflict, and what the conflict implies for the decision.

## Step 5 — Recommendation
Output a clear call:

| Verdict | Meaning |
|---|---|
| **Go** | Evidence supports building/scaling now |
| **No-go** | Kill or shelve; state the disqualifier |
| **Iterate** | Promising but reshape X, or run the cheap test first |

Include: the one-line recommendation, the top 3 reasons, the cheapest next test, and the metric that would flip the verdict.

## Step 6 — Assumptions & Confidence
End every output with an **Assumptions & Confidence** section listing each material assumption tagged **High / Medium / Low**, plus an overall confidence tag.

## Step 7 — Save & share
Save the full output to `outputs/opportunity_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing) and tell the user the exact path. If an Atlassian MCP is present, offer (do not force) to push to Confluence or create a Jira issue.
