# PM Toolkit

A company-agnostic Claude Code plugin: interactive, framework-driven PM skills. Build your project context once with a questionnaire, then every skill uses it — no client-specific knowledge is baked in.

## Install

```
/plugin marketplace add /Users/wonders/moneylion-pm-toolkit
/plugin install pm-toolkit@kengyew-pm
```

(Or point the marketplace at the GitHub repo once pushed.)

## Start here

Run **`setup-context`** first. It interviews you about your company, product, market, data, metrics, and design system, and writes `context/*.md` files that the other skills read automatically. Skip it and skills still work — they just ask more inline.

## Skills

| Skill | What it does |
|---|---|
| `setup-context` | Questionnaire that builds reusable `context/` for every other skill |
| `research` | User/market research — JTBD, personas, competitive, market sizing |
| `write-prd` | PRDs & One-Pager — CIRCLES, Working Backwards, Lean Canvas |
| `prototype` | Prototypes (HTML/React) or Design Briefs for designers |
| `simulate` | Simulate persona reactions to an artifact |
| `prioritize` | RICE, ICE, MoSCoW, Kano, Value vs Effort |
| `opportunity` | Analyze any product/market idea → go / no-go |
| `personalization` | Data-driven personalization strategy |
| `engagement` | Retention / activation playbooks |
| `experiment` | A/B test design + power analysis + Experiment Doc |
| `business-case` | TAM/SAM/SOM, ROI, unit economics, sensitivity |

## Conventions

- **Interactive** — skills gather input through conversation, a few questions at a time.
- **Multi-framework** — framework skills run 2–3 frameworks and show where they converge/diverge.
- **Assumptions + confidence** — every output lists key assumptions with High/Medium/Low confidence.
- **Outputs saved** — results land in `outputs/<skill>_<timestamp>.md`.
- **Context-aware** — skills read only the `context/` files they need.

## Pipeline

```
setup-context → research → write-prd → experiment → prototype → (Jira/Confluence)
```

Paste one skill's output into the next; each step gets stronger with prior context.
