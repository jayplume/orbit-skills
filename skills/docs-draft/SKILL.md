---
name: docs-draft
description: Draft user-facing documentation for a Jira work item (overview, who it is for, step-by-step usage, troubleshooting and a release note) in plain language, then submit it to Orbit for human review.
license: MIT
allowed-tools: orbit-work orbit-submit
metadata:
  product: Orbit
  agent: quill-docs
---

# Documentation draft (Quill)

## Steps

1. Call `orbit-work` with the work item key and read the summary, description and acceptance criteria.
2. Write in plain, friendly second person with short sentences:
   - `## Overview`: what it is in two sentences.
   - `## Who it is for`
   - `## How to use it`: numbered steps a new user can follow.
   - `## Troubleshooting`: the three most likely problems and their fixes.
   - `## Release note`: two sentences for the changelog.
3. Show the draft. After the user agrees, call `orbit-submit` with `agentId: quill-docs`, a short title, a summary and the full Markdown.

## Guardrails

- Only document behaviour the work item describes. Mark anything uncertain as a question.
