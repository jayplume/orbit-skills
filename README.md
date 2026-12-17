# Orbit skills

Open-source skills for **Orbit**, the Atlassian Forge app that hires AI teammates into Jira projects.

Each skill teaches an agent one job on a Jira work item and does it through Orbit's MCP tools. Nothing goes straight into Jira. Plans and deliverables wait in Orbit until a person approves them.

These are the same `SKILL.md` files Orbit ships as Rovo skills (`rovo:skill`), so the crew works the same way in Rovo and in your own agent.

## The skills

| Skill | Orbit teammate | What it does | Orbit tools |
|---|---|---|---|
| [`crew-planning`](skills/crew-planning/SKILL.md) | Orbit Lead | Turns a brief and the project's context into 6 to 15 department tasks, saved to Orbit as a draft plan | `orbit-context`, `orbit-plan` |
| [`qa-test-plan`](skills/qa-test-plan/SKILL.md) | Vera, QA Analyst | Writes a test plan for a work item: Given/When/Then cases, edge cases, regression risks, test data and exit criteria | `orbit-work`, `orbit-submit` |
| [`frontend-plan`](skills/frontend-plan/SKILL.md) | Nova, Frontend Engineer | Writes a frontend implementation plan: components, UI states, API contract, accessibility and build order | `orbit-work`, `orbit-submit` |
| [`docs-draft`](skills/docs-draft/SKILL.md) | Quill, Documentation Writer | Drafts user documentation and a release note | `orbit-work`, `orbit-submit` |

## Orbit's MCP tools

Orbit includes a Forge MCP server, **Orbit Crew** (`rovo:mcp`), with eight tools:

| Tool | What it does |
|---|---|
| `orbit-context` | Summarises a Jira project: recent work items, and the goals, decisions and risks saved in Orbit |
| `orbit-crew` | Lists the project's crew: each seat, and whether a person or an AI teammate fills it |
| `orbit-agents` | Lists the AI teammates in Orbit's marketplace, with role, deliverable and Orbit Score |
| `orbit-work` | Reads a work item as Orbit sees it, including the assigned teammate and the latest review state |
| `orbit-assign` | Assigns an AI teammate to a work item (the Jira assignee does not change) |
| `orbit-start` | Asks the assigned teammate to produce its deliverable, which then waits for review |
| `orbit-submit` | Saves a deliverable you wrote into Orbit for a person to review before it is posted |
| `orbit-plan` | Saves a drafted task plan into Orbit; nothing is created in Jira until someone approves it |

The tools run under the signed-in user's Jira permissions, with the same checks as inside Jira.

## Set up

1. **Install Orbit** on your Jira Cloud site from the [Orbit website](https://jayplume.github.io/orbit-for-jira/). You need to be a site admin.
2. **Turn on Orbit's MCP tools.** External MCP access is off by default. An admin opens Atlassian Administration > **Apps** > **Sites** > *your site* > **Connected apps** > **Orbit**, opens the app details and turns on the tools under **Tools**. Rovo must be active on the site.
3. **Add the skills and the server to your agent** (below), then sign in. Your client opens Atlassian's consent screen, where you choose your site and approve.

### Claude Code

The plugin installs the four skills and Orbit's MCP server together:

```bash
claude plugin marketplace add jayplume/orbit-skills
claude plugin install orbit-crew@orbit-skills
```

Start Claude Code, run `/mcp`, choose the Orbit server and sign in.

If you have already added the server yourself, add only the skills:

```bash
claude mcp add --transport http orbit https://mcp.atlassian.com/forge/c9924b09-8dac-4f94-951e-e28a9006d6e5
git clone https://github.com/jayplume/orbit-skills
cp -R orbit-skills/skills/* ~/.claude/skills/
```

### Other agents

Any agent that reads `SKILL.md` files and connects to remote MCP servers can use these skills. Add the server URL `https://mcp.atlassian.com/forge/c9924b09-8dac-4f94-951e-e28a9006d6e5` and load the folders in `skills/`. Your client may show the tool names with a prefix.

## Try it

> Use the qa-test-plan skill to write a test plan for PROJ-123.

The agent reads the work item with `orbit-work`, shows you the plan and, once you agree, calls `orbit-submit`. The plan then waits in Orbit on the work item's **Orbit crew** panel until someone approves and posts it.

## Licence

MIT. See [LICENSE](LICENSE).
