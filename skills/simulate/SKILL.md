---
name: simulate
description: Use when a product manager wants to pressure-test a product artifact — a PRD, prototype, offer, or user flow — by simulating how different personas would react before building or shipping. Triggers on "simulate personas", "how would users react to this", "role-play this offer", "what objections will this hit", "walk a persona through this flow", "gut-check this PRD", or comparing how segments evaluate competing offers, producing per-persona reactions plus a cross-persona synthesis with confidence-tagged recommendations.
---

# Simulate

**Purpose:** Simulate how personas react to a product artifact (PRD, prototype, offer, or flow) to surface objections, conversion triggers, and needed changes before you build.

This skill is interactive. Ask questions a few at a time, wait for answers, and never fabricate inputs. Personas may be inferred from context, but the artifact and persona choices must come from the user.

## Step 0 — Load context (optional, non-blocking)

If a `./context/` directory exists, read only these files when present:

- `product-context.md` — to suggest user segments as personas.
- `data-assets.md` — to ground persona behavior in real data.

Proceed without any file that is absent. Never block waiting on context. Note which files you actually used.

## Step 1 — Get the artifact

Ask: **What artifact are you testing?** Have the user paste it (PRD, prototype description, offer, or flow steps). Do not proceed without it.

## Step 2 — Choose personas

Ask which personas to simulate. Offer three sources:

- **User segments** — if `product-context.md` loaded, suggest 2–4 segments.
- **Custom personas** — user-defined; ask for a short description of each.
- **Demographic slices** — e.g. age, income, tech comfort; ask which dimensions matter.

Confirm 2–4 personas before running.

## Step 3 — Choose simulation type

| Type | Use when | Focuses on |
|---|---|---|
| First impressions | Early concept | Gut reaction in the first few seconds |
| Objection mapping | Conversion is the risk | What stops the persona from acting |
| Onboarding walkthrough | Testing a flow | Step-by-step reaction to each step |
| Offer comparison | Competing offers | How personas weigh options against each other |

Let the user pick; recommend one based on the artifact if they're unsure.

## Step 4 — Run the simulation

Produce one Markdown section per persona, copy-paste ready:

- **Background** — who they are, their context and goals.
- **Reaction** — how they respond to the artifact (in-voice where useful).
- **Objections** — what gives them pause or stops them.
- **Conversion triggers** — what would move them to act.

Ground reactions in provided/loaded context. Flag anything inferred.

## Step 5 — Cross-persona synthesis

Add a **Synthesis** section:

- **Common objections** — recurring blockers across personas.
- **Strongest signals** — what resonates most, and for whom.
- **Recommended changes** — 3–5 concrete edits to the artifact, prioritized.

## Step 6 — Assumptions & Confidence

End every output with an **Assumptions & Confidence** section, each item tagged **High / Medium / Low**.

| Assumption | Basis | Confidence |
|---|---|---|
| … | … | High/Medium/Low |

## Step 7 — Save and offer to push

Save the full output to `outputs/simulate_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing) and tell the user the exact path.

If the Atlassian MCP is present, offer (do not force) to push the result to Confluence or attach it to a Jira issue. Wait for confirmation before pushing.
