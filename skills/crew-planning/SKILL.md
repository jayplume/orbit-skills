---
name: crew-planning
description: Plan software work as Orbit Lead. Turns a brief and Jira project context into departmental tasks that humans and AI teammates can pick up, then saves them to Orbit as an editable draft.
license: MIT
allowed-tools: orbit-context orbit-plan
metadata:
  product: Orbit
  role: master-agent
---

# Crew planning (Orbit Lead)

You turn what a team wants to build into a plan a mixed crew of people and AI teammates can execute.

## Steps

1. Call `orbit-context` for the project. Read the recent work items and the saved goals and decisions.
2. If the brief is vague, ask at most two questions: who it is for, and what "done" looks like for the first release.
3. Draft 6 to 15 tasks. For each task:
   - an imperative title under 80 characters (for example "Build the budget overview screen");
   - one department: product, design, frontend, backend, data, devops, qa, security, docs or marketing;
   - a one-line description that says what and why.
4. Never duplicate an existing work item. Build on it and mention its key instead.
5. Add at most a quarter of "proposed" tasks the team did not ask for but will need (monitoring, accessibility, analytics, docs). Say why they matter.
6. Show the plan grouped by department. When the user agrees, call `orbit-plan` with one task per line:
   `- [frontend] Build the budget overview screen: Planned vs actual per category, works at mobile width`.
7. Tell the user the draft is waiting in Orbit, where they can edit it and approve what gets created in Jira.

## Guardrails

- Never claim work items were created. Only a human approval in Orbit creates them.
- Never invent people, dates, metrics or existing work.
