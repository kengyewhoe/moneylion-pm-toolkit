# CLAUDE.md

This file provides guidance to Claude Code when working in this repository. This project supports two distinct work contexts.

---

## Context 1: PM Toolkit Skills

PM Toolkit provides 10 Claude Code skills (slash commands) for the MoneyLion Consumer Marketplace PM team. No Python, no API keys — just type the command and go.

**Current Status:** Marketplace team internal use at MoneyLion
**Strategy doc:** `PM_TOOLKIT_STRATEGY.md` — approved function strategies and design decisions

### Available Skills

**Multi-framework skills (run 2+ frameworks, then convergence + synthesis):**

| Skill | Description | Frameworks |
|---|---|---|
| `/research` | User & market research | JTBD, Persona, Competitive, Market Sizing, Journey Map, Empathy Map |
| `/write-prd` | PRD generation | CIRCLES, Working Backwards, Lean Canvas, ML One-Pager, Opportunity Solution Tree |
| `/prioritize` | Feature prioritization | RICE, ICE, MoSCoW, Kano, Value vs Effort, Weighted Scoring |
| `/business-case` | Financial/strategic cases | TAM/SAM/SOM, ROI, Cost-Benefit, Unit Economics |
| `/experiment` | Experiment design + power analysis | A/B Test, Multivariate, Fake Door, Wizard of Oz, Staged Rollout |

**Single-analysis skills:**

| Skill | Description |
|---|---|
| `/prototype` | Code prototypes (HTML/React/Figma Live) or designer-ready design briefs. Reads from Figma for reference, writes to Figma for output. |
| `/simulate` | Persona reaction simulation (first impressions, objections, onboarding, offer comparison) |
| `/marketplace` | Adaptive marketplace idea analysis (any idea type) |
| `/personalization` | Data-driven personalization strategy (segmentation, signals, cold start, privacy) |
| `/engagement` | Retention/activation playbooks (trigger-action-reward, lifecycle, channels) |

### How Skills Work

- Type `/skill-name` to start (e.g., `/research`)
- Each skill gathers input conversationally, then produces analysis
- Multi-framework skills recommend 2-3 frameworks based on stage, let you choose or override
- All outputs saved to `outputs/` with timestamped filenames
- Skills load MoneyLion context automatically from `context/` and `ML Markdown Files/`

### Design Principles

- **Interactive/conversational** — All skills gather input through conversation, not one-shot prompts
- **Multi-framework comparison** — Framework-driven skills run 2-3 frameworks, surface convergence/divergence
- **Assumptions + confidence levels** — Every output lists key assumptions with confidence levels
- **Smart context injection** — Skills load only the context files they need
- **PM provides real data** — No fabricated placeholder data (especially for prototypes)
- **Experiment-to-Engine pipeline** — Skills consider how Consumer Marketplace features can scale to Engine

### Skill Files

Skills live in `.claude/skills/<name>/SKILL.md`. Each skill contains:
- YAML frontmatter (name, description)
- Role and context file references
- Interactive flow steps
- Framework analysis instructions (for multi-framework skills)
- Output rules and save instructions

---

## Context 2: MoneyLion Design Work

This project also contains comprehensive design context for MoneyLion product work (fintech design system, UX patterns, copywriting).

### Getting Started with MoneyLion Work

**Start here:** `ML Markdown Files/README.md` - Navigation index for all MoneyLion design files

The MoneyLion context consists of 4 specialized files:

1. **MLDS-4_0-Reference.md** - Design system specs (colors, typography, components, tokens)
2. **company-context.md** - Business strategy, user segments, product vision
3. **moneylion-project-instructions.md** - Design principles, voice, UX frameworks
4. **moneylion-workflow-instructions.md** - Workflow shortcuts (`/audit`, `/copy`, `/react`, etc.)

### When Working on MoneyLion Design Tasks

- **Always reference** the appropriate file(s) from `ML Markdown Files/` based on the task
- **Shorthand commands** are available (defined in `moneylion-workflow-instructions.md`)
- **Design system values** must come from `MLDS-4_0-Reference.md` - never approximate
- **Copy must follow** MoneyLion voice guidelines (no emdashes, empowering tone, first-person)
- **Prototypes** use exact MLDS tokens and render as artifacts (React/HTML)

### Task-to-File Quick Reference

| Task | Reference Files |
|---|---|
| Feature design | company-context.md + project-instructions.md |
| Prototypes | MLDS-4_0-Reference.md + workflow-instructions.md |
| Copy/UX writing | project-instructions.md |
| Token values | MLDS-4_0-Reference.md |
| Figma integration | MLDS-4_0-Reference.md + Figma MCP (`figma-read`, `figma-write`) |

---

## Agent Architecture

Tasks can be delegated to 7 specialized agents, each a subject matter expert. Agents live in `.claude/agents/` and can invoke their assigned skills directly.

| Agent | Skills Owned | Expertise |
|---|---|---|
| **Research Analyst** | `/research`, `/simulate` | User & market research, persona simulation, behavioral insights |
| **Product Strategist** | `/write-prd`, `/prioritize` | Product definition, roadmap prioritization, framework synthesis |
| **Analytics Lead** | `/business-case`, `/experiment` | Financial modeling, unit economics, experiment design, power analysis |
| **Marketplace Strategist** | `/marketplace`, `/personalization`, `/engagement` | Supply/demand analysis, recommendation logic, retention strategy |
| **Product Designer** | `/prototype` (design brief mode) | UX design, wireframes, user flows, copy, design system guidance |
| **Engineering Manager** | — (reviews & coordinates) | Technical feasibility, MLDS compliance, implementation planning |
| **Software Engineer** | `/prototype` (code mode) | Working code prototypes (HTML/React), MLDS 4.0 implementation |

### Information Flow

```
Research Analyst ──→ Product Strategist ──→ Analytics Lead
       │                    │                      │
       ▼                    ▼                      ▼
  Marketplace        Product Designer ──→  Engineering Mgr
  Strategist          (design brief)       (feasibility)
                                                  │
                                                  ▼
                                           Software Engineer
                                            (code prototype)
```

### Context Window Management (MANDATORY)

**Always delegate subtasks to agents.** The main conversation acts as an orchestrator — it routes tasks, synthesizes results, and communicates with the PM. It does NOT run skills or do deep analysis inline.

Rules:
1. **Every skill invocation MUST happen inside an agent** — never run `/research`, `/write-prd`, `/prototype`, etc. directly in the main conversation
2. **Spin up a new agent for each distinct subtask** — don't overload one agent with unrelated work
3. **Use parallel agents** when subtasks are independent (e.g., Research Analyst + Marketplace Strategist can run simultaneously)
4. **Keep the main conversation under 60% context usage** — if context is getting heavy, aggressively delegate remaining work to agents rather than continuing inline
5. **Agents are disposable** — each agent gets a fresh context window. Don't try to reuse an agent for a different task; spin up a new one

### When to Use Which Agent

- **Any skill invocation** → always delegate to the agent that owns that skill
- **Parallel analysis** → spin up multiple agents for independent workstreams
- **Sequential pipeline** → route outputs through agents in order (Research → Strategy → Analytics → Engineering)
- **Technical review** → delegate to Engineering Manager
- **Design work** → delegate to Product Designer (briefs) or Software Engineer (code)

---

## Project Organization

```
pm-toolkit/
├── CLAUDE.md                    # This file
├── PM_TOOLKIT_STRATEGY.md       # Approved function strategies & design decisions
├── .claude/agents/              # Specialized agents (subject matter experts)
│   ├── research-analyst.md
│   ├── product-strategist.md
│   ├── analytics-lead.md
│   ├── marketplace-strategist.md
│   ├── product-designer.md
│   ├── engineering-manager.md
│   └── software-engineer.md
├── .claude/skills/              # PM Toolkit skills (slash commands)
│   ├── research/SKILL.md
│   ├── write-prd/SKILL.md
│   ├── prioritize/SKILL.md
│   ├── business-case/SKILL.md
│   ├── experiment/SKILL.md
│   ├── prototype/SKILL.md
│   ├── simulate/SKILL.md
│   ├── marketplace/SKILL.md
│   ├── personalization/SKILL.md
│   └── engagement/SKILL.md
├── context/                     # MoneyLion domain knowledge (loaded by skills)
│   ├── marketplace-overview.md
│   ├── business-model.md
│   ├── partner-ecosystem.md
│   ├── data-assets.md
│   ├── ml-first-party-products.md
│   └── metrics-guide.md
├── ML Markdown Files/           # MoneyLion design context
│   ├── README.md
│   ├── MLDS-4_0-Reference.md
│   ├── company-context.md
│   ├── moneylion-project-instructions.md
│   └── moneylion-workflow-instructions.md
└── outputs/                     # Saved skill outputs (timestamped markdown)
```

---

## General Guidance

- **PM Toolkit skills**: Type `/skill-name` to run any of the 10 skills
- **Agents**: Delegate complex work to specialized agents in `.claude/agents/`
- **MoneyLion design work**: Load appropriate markdown files from `ML Markdown Files/`
- **When in doubt**: Ask which context the task belongs to
