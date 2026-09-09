---
name: write-prd
description: Generates product documents in multiple formats (One-Pager, PR/FAQ, Lean Canvas, and structured PRDs) by interviewing the user and running product frameworks. Use when someone says "write a PRD", "draft a product doc", "create a one-pager", "spec this feature", "Working Backwards", "PR/FAQ", "lean canvas", or wants to turn a rough idea or discovery notes into an engineering-ready document. Recommends frameworks by product stage, runs 2-3 of them, and synthesizes a recommended draft.
---

# Write PRD

**Purpose:** Turn a feature or initiative idea into a copy-paste-ready product document, choosing and running the product frameworks that fit its stage, then synthesizing the strongest elements into one recommended draft.

Run steps in order. Ask questions a few at a time, wait for answers, and never fabricate inputs.

## Step 0 — Load context (optional, non-blocking)

Check `./context/` for these files and read only those present. Proceed without them if absent — never block.
- `product-context.md` — product surface, users, current roadmap.
- `company-profile.md` — strategy, revenue models, platform overview.
- `metrics.md` — baseline metrics and definitions.

State which files you actually used (or "no context files found").

## Step 1 — Interview

Ask a few at a time, then wait:
1. What's the feature or initiative?
2. What problem are we solving, and for whom?
3. What stage is it? (exploration / validation / build-ready)
4. Any constraints? (timeline, tech, regulatory)
5. What does success look like?

Do not proceed until the user has answered stage and problem at minimum.

## Step 2 — Recommend frameworks by stage

| Stage | Recommended frameworks | Why |
|---|---|---|
| Exploration | Lean Canvas + Amazon Working Backwards (PR/FAQ) | Frame the bet and the customer promise before committing |
| Validation | Opportunity Solution Tree + Lean Canvas | Connect desired outcome to competing solution paths |
| Build-ready | CIRCLES + One-Pager | Structure scope and hand off to the team |

Frameworks available: **CIRCLES**, **Amazon Working Backwards (PR/FAQ)**, **Lean Canvas**, **One-Pager**, **Opportunity Solution Tree**.

Recommend 2-3, explain briefly, and let the user override.

## Step 3 — Run selected frameworks

Produce output for each selected framework separately.

- **CIRCLES:** Comprehend situation, Identify customer, Report needs, Cut through prioritization, List solutions, Evaluate tradeoffs, Summarize recommendation.
- **Working Backwards (PR/FAQ):** a mock press release (headline, sub-head, customer problem, solution, quote, availability) plus internal + external FAQ.
- **Lean Canvas:** Problem, Customer Segments, Unique Value Proposition, Solution, Channels, Revenue Models, Cost Structure, Key Metrics, Unfair Advantage.
- **Opportunity Solution Tree:** Desired Outcome → Opportunities → Solutions → Experiments.
- **One-Pager:** use the template below.

## Step 4 — Comparison and synthesis

Show a comparison table, then synthesize.

| Element | Framework A | Framework B | Framework C |
|---|---|---|---|
| Problem framing | | | |
| Target user | | | |
| Recommended solution | | | |
| Key metric | | | |

- **Convergence:** where the frameworks agree.
- **Divergence:** where they disagree and which you trust more.
- **Recommended draft:** merge the strongest elements into one document (default to the One-Pager format for build-ready work).

## One-Pager template

Use generic owner tags like **[PM]**, **[Analytics]**, **[Design]**, **[Eng]** — not company-specific teams.

| Section | Content |
|---|---|
| Objective | The single goal this initiative serves |
| Strategy Theme | Which broader strategy bet this ladders up to |
| Overview | What are we building, in plain language |
| Problem Statement + background data | The problem and supporting data/context |
| Solution Options | Candidate approaches considered |
| User Stories | As a [user], I want [X] so that [Y] |
| Success Criteria | Definition of done and what "good" looks like |
| Key Metrics / Insights | Primary and guardrail metrics [Analytics] |
| Milestones | Dated phases and checkpoints [PM] |
| Experimentation Plan | Hypothesis, test design, target lift |
| Risks | Risks and mitigations |
| Design Requirements | UX/UI needs [Design] |
| Build Requirements | Technical scope and dependencies [Eng] |
| Feedback/Concerns | Open questions from reviewers |

## Step 5 — Assumptions & Confidence

End every output with an **Assumptions & Confidence** section. List each assumption and tag it **High / Medium / Low**.

| Assumption | Basis | Confidence |
|---|---|---|
| | | High/Medium/Low |

## Step 6 — Save and offer push

- Create `outputs/` if missing.
- Save to `outputs/write-prd_<YYYYMMDD>_<HHMMSS>.md` and tell the user the exact path.
- If an Atlassian MCP is present, **offer** (don't force) to push to Confluence or create a Jira issue.
