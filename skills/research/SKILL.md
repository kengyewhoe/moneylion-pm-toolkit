---
name: research
description: Use when a product manager needs user or market research on a problem space — running JTBD, personas, competitive analysis, market sizing, user journey mapping, or empathy mapping. Triggers on "research this", "who's the user", "size this market", "map the journey", "competitive landscape", "what jobs are users hiring us for", or turning raw problem statements into structured, framework-driven research with a synthesis and confidence-tagged assumptions.
---

# Research

**Purpose:** Turn a problem space into structured user and market research using 2–3 complementary frameworks plus a convergence/divergence synthesis.

This skill is interactive. Ask questions a few at a time, wait for answers, and never fabricate inputs. If you lack an input, ask — do not invent users, numbers, or competitors.

## Step 0 — Load context (optional, non-blocking)

If a `./context/` directory exists, read only these files when present:

- `product-context.md` — to suggest user segments and product framing.
- `data-assets.md` — to ground research in data you actually have.
- `metrics.md` — to anchor sizing and success signals in real metrics.

Proceed without any file that is absent. Never block waiting on context. Note which files you actually used.

## Step 1 — Frame the problem space

Ask (a few at a time, then wait):

1. What's the problem space you want to research?
2. Who's the target user? (If `product-context.md` loaded, suggest 2–4 segments from it and ask them to confirm or override.)
3. What context do you already have? (Paste existing research, notes, or interviews — or say "skip".)

## Step 2 — Recommend frameworks

Recommend 2–3 frameworks based on stage. Show the menu, state your picks and why, and let the user override.

| Framework | Best when | Answers |
|---|---|---|
| JTBD (Jobs To Be Done) | Early / fuzzy problem | What progress is the user trying to make? |
| Persona Research | Segment unclear | Who are they, in depth? |
| Competitive Analysis | Crowded/known market | Who else solves this, and how? |
| Market Sizing | Prioritization / business case | How big is the opportunity (TAM/SAM/SOM)? |
| User Journey Mapping | Known flow, friction unclear | Where do users struggle across stages? |
| Empathy Mapping | Need qualitative depth | What do they think, feel, say, do? |

Stage guidance: **Discovery →** JTBD + Empathy Mapping + Persona. **Validation →** Competitive Analysis + Journey Mapping. **Business case →** Market Sizing + Competitive Analysis.

Confirm the final selection before running.

## Step 3 — Run each selected framework

Produce one Markdown section per framework, copy-paste ready. Use tables where useful (persona attributes, competitor matrix, TAM/SAM/SOM, journey stages). Ground every claim in user-provided context or loaded context files; flag anything inferred.

## Step 4 — Synthesis

After the per-framework sections, add a **Synthesis** section:

- **Convergence** — where frameworks agree (strongest signals).
- **Divergence** — where they conflict or diverge (open questions).
- **Recommended next steps** — 3–5 concrete actions.

## Step 5 — Assumptions & Confidence

End every output with an **Assumptions & Confidence** section listing key assumptions, each tagged **High / Medium / Low**.

| Assumption | Basis | Confidence |
|---|---|---|
| … | … | High/Medium/Low |

## Step 6 — Save and offer to push

Save the full output to `outputs/research_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing) and tell the user the exact path.

If the Atlassian MCP is present, offer (do not force) to push the result to Confluence or create a Jira issue. Wait for confirmation before pushing.
