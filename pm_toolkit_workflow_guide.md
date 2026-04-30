# PM Toolkit Workflow Guide

A step-by-step guide for Product Managers on the Consumer Marketplace team to optimize their workflow using the PM Toolkit.

---

## What is the PM Toolkit?

The PM Toolkit is a set of 10 slash commands inside Claude Code that help you produce PM artifacts faster — research docs, PRDs, experiment plans, prototypes, and more. No Python, no API keys. Just type the command and answer the prompts.

Every skill is **conversational**: it asks you questions, recommends frameworks based on your inputs, and produces structured output you can paste into Confluence, Jira, or a stakeholder deck.

---

## Getting Started

### Prerequisites

1. **Claude Code** installed (CLI, desktop app, or IDE extension)
2. **This repository** open as your working directory (`pm-toolkit/`)
3. *Optional:* Figma Desktop open with the MCP plugin running (for live Figma prototyping)

### Quick Test

Open Claude Code in the `pm-toolkit` directory and type:

```
/research
```

You should see the Research skill start asking you questions. That's it — you're ready.

---

## The PM Artifact Pipeline

The toolkit maps to your team's standard artifact flow:

```
/research  -->  /write-prd  -->  /experiment  -->  /prototype  -->  Jira
  (learn)       (One-Pager)     (Experiment Doc)   (Design Brief)   (tickets)
```

Each step can reference output from the previous step. You don't have to follow this order — every skill works standalone — but when you do chain them, context carries forward.

---

## Step-by-Step Workflows

### Workflow 1: Full Feature Development (End-to-End)

Use this when you're taking a new idea from zero to build-ready. This is the most thorough path.

#### Step 1: Research the Problem Space

**Command:** `/research`

What happens:
1. Describe the problem space you're investigating
2. Select the target user segment (credit builders, rewards seekers, etc.)
3. Paste any existing research, or skip
4. Pick a stage (Exploration, Validation, Build, Scale)
5. The toolkit recommends 2-3 research frameworks — accept or override
6. It runs all selected frameworks and produces a synthesis with convergence/divergence across them

**Output:** A research document with per-framework sections, a synthesis highlighting where frameworks agree and disagree, key assumptions with confidence levels, and recommended next steps.

**Tip:** At the Exploration stage, JTBD + Empathy Mapping are recommended. For Validation, try Persona Research + Competitive Analysis.

---

#### Step 2: Write the One-Pager / PRD

**Command:** `/write-prd`

What happens:
1. Name the feature
2. Describe the problem it solves
3. Identify the target user
4. Select the stage (Exploration, Validation, Build)
5. Note any constraints (timeline, dependencies)
6. Define what success looks like
7. The toolkit recommends 2-3 PRD frameworks — accept or override
8. It runs all selected and produces a synthesis merging the strongest elements

**Output:** A structured PRD. If you're at the Build stage, the ML One-Pager format is recommended — this matches the team's Confluence template with sections for Objective, Strategy Theme, Problem Statement, Solution Options, User Stories, Success Criteria, Milestones, Experimentation Plan, Risks, and Build Requirements.

**Tip:** Paste your `/research` output when asked for context — the PRD will build on those findings.

---

#### Step 3: Validate with Persona Simulation

**Command:** `/simulate`

What happens:
1. Paste the artifact you want to test (your PRD, a feature spec, an offer)
2. Select which user personas to simulate (ML segments or custom)
3. Choose a simulation type:
   - **First impressions** — gut reaction to the feature
   - **Objection mapping** — what stops each persona from converting
   - **Onboarding walkthrough** — step-by-step reaction to a flow
   - **Offer comparison** — how personas evaluate competing offers
4. The toolkit simulates each persona's reaction

**Output:** Per-persona reactions (background, reaction, objections, conversion triggers) plus a cross-persona synthesis highlighting common objections, strongest signals, and recommended changes.

**Tip:** Run this before writing the experiment doc — it surfaces objections you should design your experiment to address.

---

#### Step 4: Design the Experiment

**Command:** `/experiment`

What happens:
1. State your hypothesis ("If we [change], then [metric] will [direction] because [reason]")
2. Describe the treatment vs. control
3. Define your primary metric and guardrail metrics
4. Optionally paste your One-Pager for context
5. Select the experiment stage (Early, Validated, Scaling)
6. The toolkit recommends experiment frameworks — accept or override
7. It runs the analysis including **built-in power analysis**:
   - Baseline metric (e.g., 5% conversion rate)
   - Minimum detectable effect (e.g., 0.5% uplift)
   - Significance level (default 95%)
   - Statistical power (default 80%)
   - Calculated sample size per variant + estimated run duration

**Output:** An Experiment Doc matching the team's standard format (Overview, Problem Statement, Hypothesis, Key Metrics, Rollout Plan) plus the power analysis table.

**Tip:** For early-stage ideas, Fake Door + Wizard of Oz are recommended. For validated concepts, A/B Test + Multivariate.

---

#### Step 5: Create a Design Brief or Prototype

**Command:** `/prototype`

Choose one of two modes:

**Design Brief mode** (for designer handoff):
1. Describe the user story or feature
2. Optionally provide a Figma file URL for reference
3. The toolkit generates:
   - What we're building and why
   - Wireframe mockup describing the layout/flow
   - User flow (step-by-step)
   - Edge cases PMs and designers typically miss
   - Content/copy suggestions
   - Can be dropped directly into a Jira ticket

**Prototype mode** (for working code):
1. Describe the feature
2. Choose fidelity: Lo-fi (wireframe), Mid-fi (basic styling), or Hi-fi (full MLDS 4.0 tokens)
3. Choose format: HTML, React, Figma Spec, or Figma Live
4. Choose platform: Mobile (default), Web, or Responsive
5. Provide real sample data (the toolkit does not fabricate placeholder data)
6. The toolkit generates renderable code with annotation comments

**Output:** Design Brief mode: a structured document ready for designer handoff. Prototype mode: a working HTML/React file saved to `outputs/`.

**Tip:** Hi-fi prototypes use exact MoneyLion Design System (MLDS 4.0) tokens — colors, typography, spacing, components. Provide a Figma URL and the toolkit will pull component specs as reference.

---

### Workflow 2: Prioritization Session

Use this when you have a list of features and need to decide what to build next.

#### Step 1: Prioritize Features

**Command:** `/prioritize`

What happens:
1. List the features/initiatives you're scoring
2. Select the stage
3. Note any constraints
4. The toolkit recommends 2-3 prioritization frameworks:
   - **Exploration:** Kano + Value vs Effort
   - **Build-ready:** RICE + MoSCoW
5. It runs all selected frameworks and produces per-framework rankings
6. Convergence analysis: features ranked highly across all frameworks = high confidence; divergent rankings = flagged for discussion

**Output:** Per-framework ranked lists, a convergence matrix, recommended build order, features to cut/defer, and key assumptions.

**Tip:** Features are scored against the experiment-to-Engine pipeline — the toolkit flags which features can be tested in Consumer Marketplace first and scaled to Engine if successful.

---

### Workflow 3: Marketplace Idea Evaluation

Use this when evaluating a new marketplace idea — whether it's a new category, a pricing change, a partnership model change, or a UX optimization.

#### Step 1: Analyze the Idea

**Command:** `/marketplace`

What happens:
1. Describe the idea
2. State the goal
3. Identify the target user segment
4. The toolkit determines the relevant analysis lenses based on your idea type
5. It produces: market sizing, user need assessment, revenue projection, implementation complexity, impact on first-party products, and an experiment-to-Engine path

**Output:** A go/no-go recommendation with assumptions and confidence levels.

---

#### Step 2: Build the Business Case

**Command:** `/business-case`

What happens:
1. Describe the initiative
2. Explain the problem it solves
3. Identify the audience (internal stakeholder, exec, board)
4. Provide any known numbers (costs, revenue estimates, user base)
5. The toolkit recommends frameworks:
   - **New product:** TAM/SAM/SOM + Unit Economics
   - **Optimization:** ROI + Cost-Benefit
6. It runs the analysis including sensitivity analysis ("what if assumptions are wrong?")

**Output:** Per-framework analysis, unified recommendation, sensitivity analysis, and key assumptions. Always considers MoneyLion's dual revenue model (Consumer Marketplace + Engine).

---

### Workflow 4: Retention & Growth Planning

Use this when working on activation, retention, or engagement challenges.

#### Step 1: Personalization Strategy

**Command:** `/personalization`

What happens:
1. Identify the surface you're personalizing (discovery feed, offer ranking, notifications)
2. Specify available data signals (or let the toolkit suggest from ML data assets)
3. State the goal (conversion, engagement, retention, revenue)
4. Analysis covers: segmentation approach, signal-to-action mapping, cold start problem, privacy considerations

**Output:** Personalization strategy, data requirements, implementation approach, and experiment plan.

---

#### Step 2: Engagement Playbook

**Command:** `/engagement`

What happens:
1. Identify the engagement challenge (activation, retention, reactivation, cross-sell)
2. Select the user segment
3. Specify the product surface
4. Analysis covers: behavioral triggers, lifecycle stage, channel strategy, incentive design

**Output:** Engagement playbook with trigger-action-reward loops, lifecycle mapping, channel strategy, measurement plan, and experiment suggestions.

---

## Quick Reference: All 10 Commands

| Command | What It Does | When to Use |
|---|---|---|
| `/research` | Multi-framework user & market research | Starting a new problem space investigation |
| `/write-prd` | PRD / One-Pager generation | Defining what to build |
| `/prioritize` | Multi-framework feature ranking | Deciding what to build next |
| `/business-case` | Financial and strategic analysis | Justifying an initiative to stakeholders |
| `/experiment` | Experiment design + power analysis | Planning an A/B test or rollout |
| `/prototype` | Code prototype or design brief | Creating something visual for review |
| `/simulate` | Persona reaction simulation | Stress-testing an idea against user segments |
| `/marketplace` | Marketplace idea analysis | Evaluating any marketplace change |
| `/personalization` | Data-driven personalization strategy | Designing recommendation or ranking logic |
| `/engagement` | Retention/activation playbook | Solving an engagement or retention problem |

---

## Tips for Getting the Most Out of the Toolkit

### 1. Chain outputs across skills
Paste the output of one skill into the next. The pipeline `/research` -> `/write-prd` -> `/experiment` -> `/prototype` gets stronger when each step inherits context from the previous one.

### 2. Override framework recommendations
The toolkit recommends frameworks based on your stage, but you can always pick different ones. If you know you need a RICE score for a stakeholder meeting, just say so.

### 3. Provide real data
Especially for `/prototype` and `/business-case` — the toolkit never fabricates placeholder numbers. The more real data you provide (conversion rates, traffic volumes, revenue figures), the more useful the output.

### 4. Use `/simulate` early and often
Run persona simulations before you finalize a PRD or experiment plan. It's the fastest way to surface objections you haven't considered.

### 5. Use `/marketplace` for any idea type
It's not just for new categories. Use it for pricing changes, UX experiments, partnership model changes — it adapts its analysis lenses based on the idea.

### 6. All outputs are saved
Every skill output is saved to `outputs/` with a timestamped filename. You can reference previous outputs by pointing to that file.

### 7. Use Figma integration for prototypes
If you have an existing Figma file, paste the URL when running `/prototype`. The toolkit will pull component specs and use them as reference, ensuring your prototype matches the existing design language.

---

## Where Outputs Go

All skill outputs are saved to the `outputs/` directory:

```
outputs/
├── research_20260421_103045.md
├── write-prd_20260421_112030.md
├── experiment_20260421_143000.md
├── prototype_20260421_150000.html
└── ...
```

From there, copy-paste into Confluence, attach to Jira tickets, or share directly with stakeholders.

---

## FAQ

**Q: Do I need to follow the full pipeline every time?**
No. Every skill works standalone. Use `/experiment` by itself if you just need a quick test plan. Use `/simulate` if you just want to gut-check an idea.

**Q: Can I use my own frameworks?**
Yes. When the toolkit recommends frameworks, you can override and pick any available framework — or describe a custom approach.

**Q: What if I want to change something in the output?**
Just tell Claude what to change. The conversation continues after the output is generated — you can iterate, refine, or regenerate specific sections.

**Q: Does it pull live data from Confluence or Jira?**
Jira and Confluence MCP connections are active for ad-hoc use (reading/writing issues, pages, comments), but the skill flows themselves use curated context files. Live integration into skill flows is a planned enhancement.

**Q: What MoneyLion context does it know about?**
The toolkit loads curated context files covering: marketplace overview, business model, partner ecosystem, first-party products (InstaCash, Credit Builder, RoarMoney, Investments), data assets, and a metrics guide. These are loaded automatically based on which skill you run.
