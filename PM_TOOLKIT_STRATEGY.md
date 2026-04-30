# PM Toolkit Strategy — MoneyLion Consumer Marketplace

**Date:** 2026-04-02
**Status:** Approved — All 10 skills implemented
**Scope:** Marketplace team internal use (org-wide is future phase)

---

## PM Artifact Flow

The Marketplace team's standard artifact pipeline is:

**One-Pager** (`write_prd()`) → **Experiment Doc** (`experiment_design()`) → **Design Brief** (`generate_prototype()`) → **Jira tickets/epics**

Each function can reference output from the previous step. Jira ticket creation is a future enhancement.

---

## Design Principles

1. **Interactive/conversational** — All functions gather input through conversation, not one-shot prompts
2. **Multi-framework comparison** — Framework-driven functions run 2-3 frameworks per run, surface convergence/divergence
3. **Assumptions + confidence levels** — Every output lists key assumptions with confidence guestimates
4. **Smart context injection (Level 2)** — Map functions to relevant context files, load only what's needed
5. **LLM-only for v1** — No live Confluence/API pulls; context files only
6. **Structured markdown output** — All outputs are copy-paste ready for docs

---

## Functions (10 total)

### Group 1: Enhanced Existing Functions (5)

#### 1. research()

**Purpose:** Marketplace-aware user/market research

**Frameworks:** JTBD, Persona Research, Competitive Analysis, Market Sizing, User Journey Mapping, Empathy Mapping

**Interactive flow:**
1. What's the problem space?
2. Who's the target user? (suggest ML segments: credit builders, rewards seekers, etc.)
3. What context do you already have? (paste existing research or skip)
4. Toolkit recommends 2-3 frameworks. PM picks or overrides.
5. Run all selected, output comparison with convergence/divergence.

**Context files:** marketplace-overview, data-assets, metrics-guide

**Output:** Per-framework sections, synthesis highlighting convergence, key assumptions with confidence, recommended next steps.

---

#### 2. write_prd()

**Purpose:** Generate product documents in multiple formats, including ML team's One-Pager template

**Frameworks:** CIRCLES, Amazon Working Backwards (PR/FAQ), Lean Canvas, ML One-Pager, Opportunity Solution Tree

**Interactive flow:**
1. What's the feature/initiative?
2. What problem does it solve? For whom?
3. What stage? (exploration, validation, build)
4. Any constraints? (timeline, tech, regulatory)
5. What does success look like?
6. Toolkit recommends frameworks based on stage. E.g., exploration -> Lean Canvas + Working Backwards; build-ready -> CIRCLES + One-Pager.
7. Run selected, output comparison. Synthesis merges strongest elements into recommended draft.

**Context files:** marketplace-overview, business-model, metrics-guide

**ML One-Pager template (matches Confluence format):**
- Pod: Consumer Marketplace
- Authors: [PM], [PMM], [Analytics]
- Objective
- Strategy Theme: pick from Vertical expansion / Content / Engine Synergy / Personalisation
- Overview: What are we building? [Owner: PM, PMM]
- Problem Statement + background data [Owner: PM, PMM, Analytics]
- Solution Options [Owner: PM, PMM]
- User Stories [Owner: PM, PMM]
- Success Criteria [Owner: Analytics]
- Key Metrics / Insights [Owner: Analytics]
- Milestones [Owner: PM]
- Experimentation plan [Owner: Analytics]
- Risks [Owner: Analytics]
- Design requirements [Owner: PM, PMM]
- Build requirements [Owner: PM]
- Feedback/Concerns [Stakeholders]

---

#### 3. generate_prototype()

**Purpose:** Generate MoneyLion-styled prototypes and Design Briefs for the design team

**Two modes:**
- **Prototype mode** — Generates working code (HTML/React) with MLDS tokens
- **Design Brief mode** — Generates an informal document for designers: wireframe mockup + user flow, explains the user problem and how design solves it, calls out edge cases PMs/designers typically miss until development

**Options per run (Prototype mode):**
- **Fidelity:** Lo-fi wireframe, Mid-fi mockup, Hi-fi with MLDS 4.0 tokens
- **Format:** HTML, React component, Figma-ready specs
- **Platform:** Mobile (default, ML is mobile-first), Web, Responsive

**Interactive flow:**
1. What mode? (Prototype or Design Brief)
2. What's the user story or feature?
3. If Prototype: What fidelity level? What platform? (default: mobile)
4. PM provides sample API response / real data (no fabricated placeholders)
5. If Prototype: Auto-inject MLDS 4.0 tokens for hi-fi output
6. If Design Brief: Generate wireframe + user flow + edge case analysis + content ready for a Jira ticket

**Design Brief output:**
The Design Brief is an informal document to help designers create the design on Figma. It should include:
- What we're building and why (user problem + solution approach)
- Wireframe mockup describing the layout/flow
- User flow (step-by-step)
- Edge cases and scenarios PMs/designers typically miss
- Content/copy suggestions
- Can be directly used as Jira ticket content

**Context files:** MLDS-4_0-Reference.md (design tokens), moneylion-project-instructions.md (design principles for Design Brief)

**Output:** Prototype mode: renderable code + annotation comments. Design Brief mode: structured document ready for designer handoff.

---

#### 4. simulate_users()

**Purpose:** Simulate persona reactions to marketplace artifacts

**Persona sources:**
- ML user segments (credit builders, rewards seekers, early career, etc.)
- PM-defined custom personas
- Demographic slices (age, income, credit score ranges)

**Simulation types:**
- First impressions — gut reaction to a new feature/offer
- Objection mapping — what would stop each persona from converting
- Onboarding walkthrough — step-by-step reaction to a flow
- Offer comparison — how personas evaluate competing offers

**Interactive flow:**
1. What artifact are you testing? (paste PRD, prototype, offer spec, etc.)
2. Which personas? (suggest ML segments, PM can customize)
3. What type of simulation?
4. Run simulation, output per-persona reactions
5. Synthesis: common objections, strongest signals, recommended changes

**Context files:** marketplace-overview, data-assets

**Output:** Per-persona section (background, reaction, objections, conversion triggers), cross-persona synthesis with confidence levels.

---

#### 5. prioritize()

**Purpose:** Multi-framework feature/initiative prioritization

**Frameworks:** RICE, ICE, MoSCoW, Kano Model, Value vs Effort, Weighted Scoring

**Interactive flow:**
1. What features/initiatives are you scoring? (list them)
2. What stage? (exploration, validation, build, scale)
3. Any constraints? (timeline, team size, dependencies)
4. Toolkit recommends 2-3 frameworks based on stage. E.g., exploration -> Kano + Value vs Effort; build-ready -> RICE + MoSCoW.
5. Run all selected, output per-framework rankings.
6. Convergence analysis: features ranked highly across all = high confidence. Divergent = flag for discussion.

**Context files:** metrics-guide, business-model

**ML-specific:** Scores against the experiment-to-Engine pipeline — which features can be tested in Consumer Marketplace first and scaled to Engine if successful.

**Output:** Per-framework ranked list, convergence matrix, recommended build order, features to cut/defer, key assumptions with confidence.

---

### Group 2: New Marketplace-Specific Functions (5)

#### 6. marketplace_analysis()

**Purpose:** Analyze any marketplace idea (not limited to category expansion)

**Idea types include:**
- New category/vertical expansion
- Optimizing an existing category
- New offer type within a category
- Partnership model changes
- Pricing/commission structure changes
- UX changes to marketplace surfaces

**Interactive flow:**
1. What's the idea?
2. What's the goal?
3. What user segment are you targeting?
4. Toolkit determines relevant analysis lenses based on the idea
5. Analysis: market sizing, user need, revenue projection, implementation complexity, impact on first-party products, experiment-to-Engine path
6. Output: go/no-go recommendation with assumptions and confidence levels

**Context files:** marketplace-overview, partner-ecosystem, ml-first-party-products

**ML-specific:** Always considers impact on first-party products (InstaCash, Credit Builder, RoarMoney, Investments) and the experiment-to-Engine model.

---

#### 7. personalization_strategy()

**Purpose:** Design data-driven personalization using ML's data assets

**Interactive flow:**
1. What surface/experience are you personalizing? (discovery feed, offer ranking, notifications, etc.)
2. What data signals are available? (or suggest from ML data assets)
3. What's the goal? (conversion, engagement, retention, revenue)
4. Analysis: segmentation approach, signal-to-action mapping, cold start problem, privacy considerations
5. Output: personalization strategy, data requirements, implementation approach, experiment plan

**Context files:** data-assets, ml-first-party-products, marketplace-overview

---

#### 8. engagement_strategy()

**Purpose:** Retention/activation planning for marketplace users

**Interactive flow:**
1. What's the engagement challenge? (activation, retention, reactivation, cross-sell)
2. Which user segment?
3. Which product surface? (marketplace, specific category, cross-product)
4. Analysis: behavioral triggers, lifecycle stage, channel strategy, incentive design
5. Output: engagement playbook, trigger-action-reward framework, measurement plan, experiment suggestions

**Context files:** ml-first-party-products, marketplace-overview, metrics-guide

---

#### 9. experiment_design()

**Purpose:** A/B test and experiment planning with statistical rigor, producing a team-standard Experiment Doc

**Frameworks:** A/B Test, Multivariate, Fake Door / Painted Door, Wizard of Oz, Staged Rollout

**Interactive flow:**
1. What hypothesis are you testing?
2. What's the change? (new feature, UX change, pricing, etc.)
3. What metrics matter? (primary + guardrails)
4. Toolkit recommends experiment type(s) based on maturity/risk
5. Run selected frameworks, output comparison

**Power analysis (built in):**
1. What's your current baseline metric? (e.g., 5% conversion rate)
2. What's the minimum detectable effect? (e.g., 0.5% uplift)
3. Significance level? (default 95%)
4. Statistical power? (default 80%)
5. Calculate: required sample size per variant + estimated run duration based on traffic

**Experiment Doc output (team artifact format):**
The final output should be structured as an Experiment Doc matching the team's standard format:
- Overview
- Problem Statement
- Hypothesis
- Key Metrics (primary + guardrails)
- Rollout Plan (including sample size, duration, staged rollout if applicable)

This artifact is created after the One-Pager is finalized. The toolkit should ask if the PM wants to reference/paste an existing One-Pager to carry context forward.

**Context files:** metrics-guide, business-model

**ML-specific:** Always frames in experiment-to-Engine pipeline — "if this wins in Consumer Marketplace, how does it scale to Engine?"

**Output:** Experiment Doc artifact + power analysis table (sample size, duration estimate).

---

#### 10. business_case()

**Purpose:** Build the financial/strategic case for initiatives

**Frameworks:** TAM/SAM/SOM, ROI Analysis, Cost-Benefit Analysis, Unit Economics

**Interactive flow:**
1. What initiative?
2. What problem does it solve?
3. Who's the audience? (internal stakeholder, exec, board)
4. Any known numbers? (costs, revenue estimates, user base)
5. Toolkit recommends frameworks based on initiative type. E.g., new product -> TAM/SAM/SOM + Unit Economics; optimization -> ROI + Cost-Benefit.
6. Run selected, output comparison
7. Sensitivity analysis: what if assumptions are wrong?

**Context files:** business-model, metrics-guide, marketplace-overview

**ML-specific:** Always considers dual revenue model (Consumer Marketplace + Engine).

**Output:** Per-framework analysis, unified recommendation, sensitivity analysis, key assumptions with confidence.

---

## Scrapped Functions

- **funnel_analysis()** — Team uses Amplitude for this
- **partner_impact_analysis()** — Not the PM team's responsibility

---

## Context File Mapping

| Function | marketplace-overview | business-model | partner-ecosystem | ml-first-party-products | data-assets | metrics-guide | MLDS-4_0-Reference |
|---|---|---|---|---|---|---|---|
| research | x | | | | x | x | |
| write_prd | x | x | | | | x | |
| generate_prototype | | | | | | | x |
| simulate_users | x | | | | x | | |
| prioritize | | x | | | | x | |
| marketplace_analysis | x | | x | x | | | |
| personalization_strategy | x | | | x | x | | |
| engagement_strategy | x | | | x | | x | |
| experiment_design | | x | | | | x | |
| business_case | x | x | | | | x | |

---

## Architecture Decisions

- **Claude Code skills:** Each function is a Claude Code skill (`.claude/skills/<name>/SKILL.md`), invoked via `/skill-name` slash commands. No Python code, no API keys, no custom CLI — Claude Code is the runtime.
- **Interactive/conversational:** All skills gather input through multi-step conversation, not one-shot prompts or argparse flags.
- **Smart context (Level 2):** Each skill's SKILL.md declares which context files to load. Claude Code reads only those files per invocation.
- **Output persistence:** All skill outputs saved to `outputs/` with timestamped filenames (`{skillname}_YYYYMMDD_HHMMSS.{ext}`)
- **LLM-only for v1:** No live Confluence/API pulls; context files only
- **Atlassian MCP (v1.1):** Jira and Confluence MCP tools are now connected for reading/writing issues, pages, and comments. Not yet integrated into skill flows — available for ad-hoc use.

### Project Structure

```
pm-toolkit/
├── CLAUDE.md                    # Claude Code project instructions
├── PM_TOOLKIT_STRATEGY.md       # This file — approved strategies & decisions
├── .claude/
│   ├── skills/                  # PM Toolkit skills (10 slash commands)
│   │   ├── research/SKILL.md
│   │   ├── write-prd/SKILL.md
│   │   ├── prioritize/SKILL.md
│   │   ├── business-case/SKILL.md
│   │   ├── experiment/SKILL.md
│   │   ├── prototype/SKILL.md
│   │   ├── simulate/SKILL.md
│   │   ├── marketplace/SKILL.md
│   │   ├── personalization/SKILL.md
│   │   └── engagement/SKILL.md
│   └── settings.local.json     # Permissions & MCP server config
├── context/                     # MoneyLion domain knowledge (loaded by skills)
│   ├── marketplace-overview.md
│   ├── business-model.md
│   ├── partner-ecosystem.md
│   ├── data-assets.md
│   ├── ml-first-party-products.md
│   └── metrics-guide.md
├── ML Markdown Files/           # MoneyLion design context
│   ├── README.md                # Navigation index
│   ├── MLDS-4_0-Reference.md
│   ├── company-context.md
│   ├── moneylion-project-instructions.md
│   └── moneylion-workflow-instructions.md
└── outputs/                     # Saved skill outputs (timestamped markdown/HTML)
```

---

## Completed Enhancements (Post-v1)

- **Atlassian MCP integration** — Jira and Confluence MCP servers connected. Can read/write issues, pages, comments, and sprints. Available for ad-hoc use alongside skills.

## Future Enhancements

- Confluence integration into skill flows (auto-pull from MPL space, write skill outputs back to Confluence)
- Jira ticket creation from skill outputs (e.g., `/write-prd` → create epic + stories)
- Context versioning (track what changed and why)
- PM-triggered context updates
- Competitive landscape monitoring (reactive)
- Guide doc for onboarding other PMs
- Stakeholder communication agents (email, updates)
- Org-wide rollout (beyond Marketplace team)
