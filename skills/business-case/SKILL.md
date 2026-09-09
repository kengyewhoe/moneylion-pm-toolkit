---
name: business-case
description: Builds the financial and strategic case for an initiative using market-sizing and economics frameworks, with explicit formulas, shown arithmetic, and a sensitivity analysis. Use when someone says "build a business case", "justify this investment", "size the market", "TAM SAM SOM", "ROI analysis", "cost-benefit", "unit economics", "LTV CAC", or needs to convince a stakeholder, exec, or board that an initiative is worth funding. Recommends frameworks by initiative type, runs 2-3, and stress-tests the assumptions.
---

# Business Case

**Purpose:** Construct the financial and strategic argument for an initiative — sizing the opportunity and its economics — with formulas shown, arithmetic worked out, and assumptions stress-tested.

Run steps in order. Ask questions a few at a time, wait for answers, and never fabricate numbers — if a number is unknown, mark it as an assumption.

## Step 0 — Load context (optional, non-blocking)

Check `./context/` for these files and read only those present. Proceed without them if absent — never block.
- `company-profile.md` — strategy, revenue models, platform overview.
- `metrics.md` — baseline metrics, costs, and definitions.
- `market-context.md` — market size, segments, competitors.

State which files you actually used (or "no context files found").

## Step 1 — Interview

Ask a few at a time, then wait:
1. What's the initiative?
2. What problem does it solve?
3. Who's the audience for this case? (internal stakeholder / exec / board)
4. Any known numbers? (costs, revenue estimates, user base, price points)

Do not proceed until the initiative and audience are answered.

## Step 2 — Recommend frameworks by type

| Initiative type | Recommended frameworks | Why |
|---|---|---|
| New product / new market | TAM/SAM/SOM + Unit Economics | Size the opportunity and prove per-unit viability |
| Optimization / improvement | ROI Analysis + Cost-Benefit Analysis | Weigh return against cost of an incremental change |

Frameworks available: **TAM/SAM/SOM**, **ROI Analysis**, **Cost-Benefit Analysis**, **Unit Economics**.

Recommend 2-3, explain briefly, and let the user override.

## Step 3 — Run selected frameworks (show formulas and arithmetic)

For every calculation, state the formula, plug in the numbers, and show the working. Never present a result without the math behind it.

**TAM/SAM/SOM**
- TAM = total number of potential customers × average annual revenue per customer.
- SAM = TAM × % reachable by your channels/geography.
- SOM = SAM × realistic % market share you can capture.

**ROI Analysis**
- ROI = (gain − cost) / cost, expressed as a percentage.

**Cost-Benefit Analysis**
- Net benefit = total benefits − total costs.
- Benefit-cost ratio = total benefits / total costs.
- List one-time vs recurring costs and quantified vs qualitative benefits.

**Unit Economics**
- LTV = average revenue per user per period × gross margin % × average lifespan (periods). (Or ARPU × gross margin ÷ churn rate.)
- CAC = total sales & marketing spend / new customers acquired.
- LTV:CAC ratio = LTV / CAC (target ≥ 3:1).
- Payback period = CAC / (monthly revenue per user × gross margin %).

## Step 4 — Comparison

Show a comparison table across the frameworks run.

| Metric | Framework A | Framework B |
|---|---|---|
| Headline number | | |
| Key assumption | | |
| Verdict | | |

Note where the frameworks **converge** and where they **diverge**, and which you trust more.

## Step 5 — Sensitivity analysis

Vary the key assumptions and show the effect as a table.

| Assumption | Pessimistic | Base | Optimistic |
|---|---|---|---|
| e.g. conversion rate | | | |
| e.g. CAC | | | |
| Resulting ROI / LTV:CAC | | | |

State which assumption the case is most sensitive to.

## Step 6 — Assumptions & Confidence

End every output with an **Assumptions & Confidence** section. List each assumption and tag it **High / Medium / Low**.

| Assumption | Basis | Confidence |
|---|---|---|
| | | High/Medium/Low |

## Step 7 — Save and offer push

- Create `outputs/` if missing.
- Save to `outputs/business-case_<YYYYMMDD>_<HHMMSS>.md` and tell the user the exact path.
- If an Atlassian MCP is present, **offer** (don't force) to push to Confluence or create a Jira issue.
