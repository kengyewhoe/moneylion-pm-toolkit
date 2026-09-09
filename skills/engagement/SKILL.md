---
name: engagement
description: >-
  Plans activation, retention, reactivation, and cross-sell for a user segment on a
  product surface. Use when a PM says "improve retention", "boost activation", "win
  back churned users", "reactivate dormant users", "cross-sell", "engagement plan",
  "lifecycle marketing", "which triggers should we send", "notification strategy", or
  "reduce drop-off". Returns an engagement playbook, a trigger-action-reward framework,
  a measurement plan, and experiment suggestions. Interactive: asks a few questions at
  a time and waits.
---

# Engagement Planning

**Purpose:** Build a retention/activation plan for a specific segment and surface, anchored on a trigger-action-reward framework.

## Step 0 — Load context (optional, non-blocking)
Check `./context/` and read only what helps: `product-context.md`, `metrics.md`. If a file is missing, proceed without it and note the gap. Never block. State which files you actually used.

## Step 1 — Frame the challenge (ask, then wait)
Ask 2–3 questions at a time. Do not fabricate segments, metrics, or channels.

1. **What's the engagement challenge?** (activation, retention, reactivation, or cross-sell)
2. **Which user segment?** (new, active, at-risk, dormant, power users, etc.)
3. **Which product surface?** (the flow/screen/channel this plays out on)

Wait for answers before continuing.

## Step 2 — Choose lenses (2–3)
Recommend a default set by challenge type; allow override.

| Challenge | Recommended lenses |
|---|---|
| Activation | Lifecycle stage · Behavioral triggers · Incentive design |
| Retention | Behavioral triggers · Lifecycle stage · Channel strategy |
| Reactivation | Channel strategy · Incentive design · Behavioral triggers |
| Cross-sell | Lifecycle stage · Incentive design · Channel strategy |

## Step 3 — Run the analysis
Produce per-lens output. Do not invent metrics the user hasn't provided.

- **Behavioral triggers** — the events/thresholds that should prompt an intervention (and the ones that signal disengagement).
- **Lifecycle stage** — where the segment sits, the next milestone, and the "aha" moment that predicts stickiness.
- **Channel strategy** — which channels fit the segment and moment (in-app, push, email, etc.), frequency, and fallback.
- **Incentive design** — what reward/nudge moves behavior without eroding margin or training the wrong habit.

### Per-lens output + synthesis
Short read per lens, then a **convergence / divergence** note: where lenses agree and where, e.g., an incentive conflicts with the healthy lifecycle behavior.

## Step 4 — Output
Assemble:

1. **Engagement playbook** — the plan in plain terms: who, when, on what surface, and why now.
2. **Trigger → Action → Reward framework:**

| Trigger | Action (what we do) | Reward (user gets) | Channel | Guardrail |
|---|---|---|---|---|

3. **Measurement plan** — primary metric, supporting metrics, guardrails, and the counterfactual (how you'll know it worked).
4. **Experiment suggestions** — 1–3 tests, each with hypothesis, variant, metric, and win condition. Frame as: test cheaply first, scale if it wins.

## Step 5 — Assumptions & Confidence
End with an **Assumptions & Confidence** section: each material assumption tagged **High / Medium / Low**, plus an overall tag.

## Step 6 — Save & share
Save the full output to `outputs/engagement_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing) and tell the user the exact path. If an Atlassian MCP is present, offer (do not force) to push to Confluence or create a Jira issue.
