---
name: prototype
description: Generates styled, working prototypes (HTML or React) and informal Design Briefs for designers from a user story or feature idea. Use when a PM says "prototype this", "mock this up", "build a quick prototype", "make a wireframe", "hi-fi mockup", "spec this for design", "write a design brief", "turn this into a Jira ticket for design", or wants a clickable/coded artifact or a designer-ready brief covering problem, solution, layout, user flow, edge cases, and copy. Company-agnostic; uses your design system tokens when available.
---

Purpose: turn a feature idea or user story into either a styled working prototype (code) or a designer-ready Design Brief.

## Step 0 — Load context (optional, non-blocking)
Look in `./context/` and read only what exists; proceed without them if absent. Name the exact files you used.
- `design-system.md` — tokens, components, spacing, type scale (for hi-fi prototypes).
- `product-context.md` — product surface, users, conventions.
Never block waiting on context. If a file is missing, say so briefly and continue.

## Step 1 — Ask which mode (wait for answer)
Ask 1-2 questions at a time, then wait. Do not fabricate answers.

1. **Which mode?**
   - **Prototype mode** — working code you can run/click.
   - **Design Brief mode** — an informal doc for designers, usable directly as a Jira ticket.
2. **What's the user story / feature?** (e.g. "As a user, I want to…") What problem does it solve?

## Step 2 — Mode-specific questions (wait for answers)

### If Prototype mode
| Option | Choices | Default |
|---|---|---|
| Fidelity | Lo-fi wireframe / Mid-fi mockup / Hi-fi (design tokens) | ask |
| Format | HTML / React component / Figma-ready specs | ask |
| Platform | Mobile / Web / Responsive | Mobile |

Then ask for **sample or real API data** to render. **Do NOT fabricate placeholder data** — request a JSON sample, endpoint shape, or real values. If the user has none, ask them to describe the fields and note the data as assumed.

### If Design Brief mode
No fidelity/format questions. Confirm the user problem and target user, then proceed to Step 4.

## Step 3 — Prototype build
- Lo-fi: structural boxes, no styling beyond layout.
- Mid-fi: real layout, neutral styling, realistic spacing/type.
- Hi-fi: inject **your design system tokens** from `design-system.md` (colors, spacing, radii, type, components). If absent, use tasteful neutral defaults and tag this Low confidence.
- Render with the user's supplied data only.
- Format: single-file runnable HTML, a self-contained React component, or written Figma-ready specs (frames, tokens, states, redlines).
- Platform default is mobile viewport unless told otherwise.

## Step 4 — Design Brief build
Produce this full brief (Markdown), written informally for designers and copy-ready as a Jira ticket:

1. **What we're building & why** — user problem + proposed solution, in plain language.
2. **Wireframe mockup** — describe layout and flow (sections, hierarchy, key components) in words/ASCII.
3. **Step-by-step user flow** — numbered path from entry to completion.
4. **Edge cases & scenarios** — the empty/error/loading/permission/offline/limit cases PMs and designers miss until development.
5. **Content & copy suggestions** — headings, button labels, empty-state and error strings.

## Step 5 — Output & handoff
- Save to `outputs/prototype_<YYYYMMDD>_<HHMMSS>.{md|html}` (create `outputs/` if missing). Tell the user the exact path.
- Prototype code → `.html`; briefs and specs → `.md`.
- End every output with an **Assumptions & Confidence** section tagging each assumption **High / Medium / Low** (e.g. missing tokens or assumed data = Low).
- If an Atlassian MCP is present, offer (don't force) to push the brief to Confluence or create a Jira ticket. Ask before pushing.

## Guiding note
Favor cheap-to-test first, scale if it wins: start at the lowest fidelity that answers the open question.
