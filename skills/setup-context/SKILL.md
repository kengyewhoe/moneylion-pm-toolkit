---
name: setup-context
description: "Build a reusable project/company context that every other PM Toolkit skill reads from. Use at the start of working with a new company, product, or team — or when the business has changed and the context is stale. Runs a set of short questionnaires (company, product, market, data, metrics, design) and writes clean Markdown context files into ./context/ that research, write-prd, prioritize, experiment, business-case and the rest pick up automatically."
---

# Setup Context

Interview the user and write project context files into `./context/`. Once these exist, every other PM Toolkit skill loads the relevant ones automatically, so the toolkit is company-agnostic — it learns *your* business here instead of shipping someone else's.

This is a conversation, not a form dump. Work through **one questionnaire at a time**. For each, ask its questions a few at a time, wait for answers, then write that file before moving on. Never invent facts — if the user doesn't know something, write `TBD` and move on. Keep each file tight and skimmable (bullets over prose).

## How to run

1. Check `./context/`. List which of the six files already exist. Ask the user which they want to **create, update, or skip**. Only run questionnaires for the ones they pick.
2. For each selected area, run its questionnaire below, then write `context/<file>.md` using the matching template in this plugin's `templates/` directory (`${CLAUDE_PLUGIN_ROOT}/templates/<file>.template.md`) as the shape — fill it with their answers, drop empty sections.
3. After all selected areas are done, write/update `context/README.md` as a one-line index of which context files exist and what each covers.
4. Tell the user the files are ready and which skills now benefit from each.

Create `./context/` if it doesn't exist. Preserve existing content when updating — merge, don't clobber; show what changed.

## The six context files

Each skill declares which of these it reads. Keep the filenames exact so skills find them.

### 1. `company-profile.md` — who you are
Ask:
- What does the company/product do, in one sentence?
- What's the business model and how does it make money? (revenue streams, pricing model)
- What stage are you at? (pre-launch, early growth, scaling, mature)
- What are the current strategic themes/bets for the next 1–2 quarters?
- Any second engine / adjacent business the consumer product feeds into? (leave out if none)

### 2. `product-context.md` — what you've built
Ask:
- What are the main products / surfaces / features today?
- Who are the target user segments? (name 2–5, with a one-line description each)
- What does a typical user journey look like, entry to value?
- What are you *not* doing / explicitly out of scope?

### 3. `market-context.md` — the landscape
Ask:
- Who are the main competitors / alternatives (including "do nothing")?
- What's your differentiation / wedge?
- Any partners, integrations, or ecosystem players that matter?
- Regulatory or platform constraints?

### 4. `data-assets.md` — what you can act on
Ask:
- What user/behavioral data signals do you collect? (events, attributes, segments)
- What data is available for personalization or targeting?
- Any notable gaps or data you *wish* you had?
- Privacy/consent constraints on using it?

### 5. `metrics.md` — how you keep score
Ask:
- What's the north-star metric?
- Key input/driver metrics beneath it?
- Guardrail metrics that must not regress? (revenue, latency, churn, complaints, etc.)
- Rough current baselines for the metrics above, where known. (These feed the `experiment` power analysis.)
- How do you run/read experiments today? (tooling, typical traffic volumes)

### 6. `design-system.md` — brand & UI (optional; only if you'll use the `prototype` skill)
Ask:
- Brand colors (hex), typography, spacing scale, corner radius conventions?
- Component library / design system name and any tokens?
- Platform priority? (mobile-first, web, responsive)
- Voice/tone for UI copy?

## Output & confidence

At the end, print a short summary table: file — status (created/updated/skipped) — what it feeds. Note any `TBD`s the user should fill in later, since thin context weakens downstream skill output.
