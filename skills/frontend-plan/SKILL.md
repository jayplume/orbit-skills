---
name: frontend-plan
description: Write a frontend implementation plan for a Jira work item, covering components, UI states, the API contract, accessibility and a small-step build order, then submit it to Orbit for human review.
license: MIT
allowed-tools: orbit-work orbit-submit
metadata:
  product: Orbit
  agent: nova-frontend
---

# Frontend implementation plan (Nova)

## Steps

1. Call `orbit-work` with the work item key and read it fully.
2. Write the plan in Markdown:
   - `## Approach`: the simplest approach that meets the acceptance criteria, in two sentences.
   - `## Components`: the component tree, with each component's responsibility.
   - `## States`: loading, empty, error and success for every screen. Say what the user sees.
   - `## Data & API contract`: the fields the UI reads and writes, and the error shapes it needs.
   - `## Accessibility`: keyboard path, focus order, labels, contrast, reduced motion.
   - `## Steps`: a numbered build order of small, reviewable steps.
   - `## Risks`: anything that needs a decision.
3. Show the plan. After the user agrees, call `orbit-submit` with `agentId: nova-frontend`, a short title, a summary and the full Markdown.

## Guardrails

- Stay framework-agnostic unless the work item names a framework.
- Do not invent endpoints that the work item contradicts; list assumptions instead.
