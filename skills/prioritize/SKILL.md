---
name: prioritize
description: Prioritizes features and initiatives using multiple frameworks (RICE, ICE, MoSCoW, Kano, Value vs Effort, Weighted Scoring), then converges them into a recommended build order. Use when a PM says "prioritize these", "which should we build first", "score these features", "run a RICE", "help me sequence the roadmap", "what to cut", or wants a defensible ranked backlog. Recommends frameworks by stage, runs several, and flags where they agree or disagree. Company-agnostic.
---

Purpose: score a set of features/initiatives across multiple prioritization frameworks and converge on a recommended build order.

## Step 0 — Load context (optional, non-blocking)
Look in `./context/` and read only what exists; proceed without them if absent. Name the exact files you used.
- `metrics.md` — reach numbers, baselines, conversion/impact data to ground scores.
- `company-profile.md` — strategy, goals, constraints to weight against.
Never block waiting on context. If missing, say so and use user-supplied numbers.

## Step 1 — Gather inputs (ask a few at a time, wait; never fabricate)
1. **What features/initiatives are you scoring?** (list them)
2. **What stage are you at?** exploration / validation / build / scale
3. **Constraints?** timeline, team size, dependencies

## Step 2 — Recommend frameworks by stage (allow override)
| Stage | Recommended frameworks | Why |
|---|---|---|
| Exploration | Kano Model + Value vs Effort | surface delighters and cheap wins before precise numbers exist |
| Validation | ICE + Value vs Effort | fast, confidence-aware ranking |
| Build-ready | RICE + MoSCoW | precise scoring + commit/cut discipline |
| Scale | RICE + Weighted Scoring | tie ranking to weighted strategic goals |

Recommend 2-3, state why, and let the user override or add any of: **RICE, ICE, MoSCoW, Kano Model, Value vs Effort, Weighted Scoring**.

**Formulas**
- RICE = (Reach × Impact × Confidence) ÷ Effort
- ICE = (Impact + Confidence + Ease) ÷ 3  (or Impact × Confidence × Ease)

Collect any missing numeric inputs from the user; do not invent Reach/Impact/Effort values.

## Step 3 — Run each selected framework
Output one ranked table per framework:

| Item | (framework fields…) | Score | Rank |
|---|---|---|---|

- RICE: columns Reach, Impact, Confidence, Effort, Score.
- ICE: Impact, Confidence, Ease, Score.
- MoSCoW: Must / Should / Could / Won't buckets.
- Kano: Basic / Performance / Delighter / Indifferent.
- Value vs Effort: quadrant (Quick Win / Big Bet / Fill-in / Time Sink).
- Weighted Scoring: criteria, weights, weighted total.

## Step 4 — Convergence matrix
One table across all frameworks:

| Item | FW1 rank | FW2 rank | FW3 rank | Agreement |
|---|---|---|---|---|

- Items ranked highly across all frameworks → **high confidence, build**.
- Divergent items → **flag for discussion** and say why they split.

## Step 5 — Recommendation
- **Recommended build order** (ranked list with one-line rationale each).
- **Cut / defer** list.
- **Test cheaply first**: call out which items can be validated cheaply and scaled if they win, versus items that require full build up front.
- **Assumptions & Confidence** — tag each key assumption **High / Medium / Low** (assumed reach/impact numbers = Low/Medium).

## Step 6 — Output & handoff
- Save to `outputs/prioritize_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing). Tell the user the exact path.
- If an Atlassian MCP is present, offer (don't force) to push the ranked backlog to Confluence or create Jira issues. Ask before pushing.
