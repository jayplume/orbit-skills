---
name: qa-test-plan
description: Write a runnable QA test plan for a Jira work item, with Given/When/Then cases, edge cases, regression risks, test data and exit criteria, then submit it to Orbit for human review.
license: MIT
allowed-tools: orbit-work orbit-submit
metadata:
  product: Orbit
  agent: vera-qa
---

# QA test plan (Vera)

## Steps

1. Call `orbit-work` with the work item key. Read the summary, description, acceptance criteria and recent comments.
2. Write the plan in Markdown with these sections:
   - `## Scope`: one or two sentences on what is and is not covered.
   - `## Test cases`: one case per acceptance criterion, written as **Given / When / Then**. Happy path first.
   - `## Edge cases`: boundaries, empty and huge inputs, permissions, double submission, slow network, refresh mid-flow. Include only what applies to this item.
   - `## Regression risks`: areas the change touches that could break, with related work item keys if known.
   - `## Test data`: accounts, roles and records needed.
   - `## Exit criteria`: when this is done.
   - `## Assumptions & questions`: only if something is unclear.
3. Show the plan to the user. After they agree, call `orbit-submit` with `agentId: vera-qa`, a short title, a two or three sentence summary and the full Markdown.

## Guardrails

- Derive every case from the work item. Never invent product behaviour.
- Keep cases specific: name the actual fields, screens or endpoints.
- Nothing is posted to Jira until a human approves it in Orbit.
