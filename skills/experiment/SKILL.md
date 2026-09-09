---
name: experiment
description: "Design an A/B test or experiment with statistical rigor and produce a team-standard Experiment Doc. Use when planning an A/B test, multivariate test, fake-door / painted-door test, Wizard of Oz test, or staged rollout, or when you need a power analysis (required sample size and run duration) for a product change. Runs an interactive interview, recommends the right experiment framework(s) for the maturity/risk of the idea, computes sample size and duration, and outputs a copy-paste-ready Experiment Doc plus a power-analysis table."
---

# Experiment Design

Design a rigorous experiment and produce an **Experiment Doc** the team can drop straight into Confluence/Notion, plus a **power-analysis table** (sample size per variant + estimated run duration).

This skill is interactive and conversational. Gather inputs step by step — never dump all questions at once, and never fabricate answers the user hasn't given. Ask, wait, then continue.

## Step 0 — Load context (optional, non-blocking)

If a `context/` directory exists in the current project (created by the `setup-context` skill), read any of these that are present and let them inform metric baselines, guardrails, and audience sizing: `metrics.md`, `product-context.md`, `company-profile.md`. If none exist, proceed without them — do **not** block on missing context.

Also ask once, up front: **"Do you have an existing PRD / One-Pager for this you'd like me to reference?"** If yes, read the pasted/linked doc and carry its problem statement and success criteria forward so the Experiment Doc stays consistent with it.

## Step 1 — Interview

Ask these in order, conversationally. Adapt follow-ups to answers.

1. **Hypothesis.** Push the user to state it as: *"If we [change], then [metric] will [direction] because [reason]."* If they give a vague idea, help them shape it into this form and confirm.
2. **The change.** What exactly is being changed? (new feature, UX/copy change, pricing, algorithm, flow.) One variant or several?
3. **Metrics.**
   - **Primary metric** — the one that decides success. Exactly one.
   - **Guardrail metrics** — must-not-harm metrics (e.g. revenue, latency, complaint rate, churn).
   - **Secondary metrics** — nice-to-know signals.
4. **Maturity / risk.** Is the idea *early* (unvalidated, cheap to fake), *validated* (worth building and measuring precisely), or *scaling* (proven, rolling out)? How risky is it if it's wrong (reversible tweak vs. hard-to-undo)?
5. **Audience & traffic.** Who is eligible, and roughly how many eligible users/events per day? (Needed for duration.) If unknown, flag duration as an estimate to be filled in.

## Step 2 — Recommend framework(s)

Based on maturity/risk, recommend 1–2 frameworks and say why. Let the user accept or override.

| Framework | Use when | What it is |
|---|---|---|
| **Fake Door / Painted Door** | Early, cheap validation of demand | Show the entry point (button/offer) before the feature exists; measure click/intent. |
| **Wizard of Oz** | Early, validate value with manual backend | Users think it's automated; humans fulfill it behind the scenes. |
| **A/B Test** | Validated idea, one change, clean metric | Randomized control vs. one treatment. |
| **Multivariate (MVT)** | Validated, several elements to tune together | Test combinations of multiple variables; needs much more traffic. |
| **Staged Rollout** | Scaling / higher-risk changes | Ramp exposure (1% → 5% → 25% → 100%) watching guardrails; can gate on stats at each stage. |

Rules of thumb: early-stage → Fake Door and/or Wizard of Oz. Validated → A/B Test (add MVT only if traffic is large and there are genuinely interacting variables). Scaling or risky-to-reverse → Staged Rollout, optionally with an A/B holdback.

## Step 3 — Power analysis (built in)

Collect:
1. **Baseline** metric value (e.g. 5% conversion; or a mean + std dev for a continuous metric).
2. **Minimum detectable effect (MDE)** — the smallest change worth detecting. Clarify absolute vs. relative (e.g. "+0.5pp" absolute vs. "+10%" relative) and restate it back.
3. **Significance level** — default **95%** (α = 0.05, two-sided).
4. **Statistical power** — default **80%** (β = 0.20).
5. **Number of variants** (control + N treatments).

Then **compute** (do the arithmetic explicitly, show your working):

**Proportion / conversion metric** (per variant):

```
n = ( z_α/2 + z_β )² · [ p₁(1−p₁) + p₂(1−p₂) ] / (p₂ − p₁)²
```
where `p₁` = baseline, `p₂` = baseline + MDE (absolute).

**Continuous metric** (per variant):

```
n = 2 · ( z_α/2 + z_β )² · σ² / Δ²
```
where `σ` = std dev, `Δ` = MDE (in the metric's units).

Z-values:

| Confidence | z_α/2 (two-sided) | | Power | z_β |
|---|---|---|---|---|
| 90% | 1.645 | | 80% | 0.84 |
| 95% | 1.96 | | 90% | 1.28 |
| 99% | 2.576 | | 95% | 1.645 |

Quick sanity check for the common 95% / 80% conversion case: `n ≈ 16 · p(1−p) / (MDE_abs)²`. Use it only to sanity-check the exact formula above, not to replace it.

**Total sample** = n × number of variants. **Duration (days)** = total sample ÷ daily eligible traffic (round up; state the assumed daily traffic). If several treatments or an MVT, note that traffic splits across arms and duration grows accordingly. Flag if the run would exceed ~4–6 weeks (seasonality/novelty risk) and suggest raising MDE or narrowing the audience.

Present the numbers as a **power-analysis table**:

| Parameter | Value |
|---|---|
| Baseline | … |
| MDE | … (absolute / relative) |
| Confidence / Power | 95% / 80% |
| Variants | control + N |
| Sample per variant | … |
| Total sample | … |
| Daily eligible traffic | … |
| Estimated duration | … days |

## Step 4 — Output the Experiment Doc

Produce the Experiment Doc in exactly this structure (Markdown, copy-paste ready):

```markdown
# Experiment: <short name>

## Overview
<1–2 sentences: what we're testing and why now.>

## Problem Statement
<The user/business problem this addresses. Carry from the PRD if one was referenced.>

## Hypothesis
If we <change>, then <primary metric> will <direction> because <reason>.

## Experiment Design
- **Framework:** <chosen framework(s) + one line on why>
- **Variants:** Control = <…>; Treatment(s) = <…>
- **Audience / eligibility:** <who is in the experiment>
- **Randomization / unit:** <user / session / device>

## Key Metrics
- **Primary:** <metric + success threshold>
- **Guardrails:** <metrics that must not regress>
- **Secondary:** <nice-to-know>

## Rollout Plan
- **Sample size:** <per variant> (total <…>)
- **Duration:** <…> days at <…> daily eligible traffic
- **Ramp:** <if staged rollout: 1% → 5% → 25% → 100%, gates at each step>
- **Decision rule:** ship if primary hits <threshold> at 95% significance and no guardrail regresses.

## Power Analysis
<the power-analysis table from Step 3>

## Assumptions & Confidence
- <assumption> — confidence: High / Medium / Low
- …

## Risks
- <what could invalidate results or harm users; mitigations>
```

Every assumption (baseline, traffic, MDE realism) must be listed under **Assumptions & Confidence** with a High/Medium/Low confidence tag. Commit to a clear decision rule.

## Step 5 — Save

Save the finished doc to `outputs/experiment_<YYYYMMDD>_<HHMMSS>.md` (create `outputs/` if missing). Tell the user the path. Offer, but don't force, to also copy it into an existing PRD or push it to Confluence/Jira if the Atlassian MCP is connected.
