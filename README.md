# E2E SDLC with GitHub Copilot — Workshop

> **Audience**: Developers, Tech Leads, Architects  
> **Total Duration**: ~55 min mandatory + ~30 min optional (see two-track map below)  
> **Pre-requisites**: VS Code with GitHub Copilot Chat extension, Node/Python/Java runtime, Git CLI, GitHub Copilot access, GitHub MCP, Mermaid extension for VS code.

---

## What You Will Build

An **Intelligent Task Management System (ITMS)** — a realistic business application that covers every phase of the Software Development Life Cycle, all guided by GitHub Copilot.

The system enables teams to create, assign, and track tasks, manage task dependencies, monitor project progress, and identify bottlenecks — all key pain points for software teams working across multiple members and workstreams.

**Core capabilities from [`requirement.md`](requirement.md):**

| Capability | Description |
|---|---|
| **Task Creation** | Create tasks with ID, title, priority, status, assignee, and due date |
| **Task Assignment** | Assign or reassign tasks to team members |
| **Dependency Management** | Link tasks with dependencies; auto-mark blocked tasks |
| **Status Tracking** | Track To Do / In Progress / Blocked / Completed with history |
| **Filtering & Listing** | Query tasks by status, priority, assignee, or due date |
| **Progress Summary** | Dashboard showing total, completed, in-progress, and blocked counts |

> The requirement is already in [`requirement.md`](requirement.md). You do **not** need to write the application yourself — Copilot does the heavy lifting. Your job is to learn how to **direct Copilot effectively** through each SDLC phase.

---

## Prerequisites

Participants should have the following set up before starting the workshop:

- [VS Code](https://code.visualstudio.com/download) with GitHub Copilot Chat extension
- Node/Python/Java runtime/.net SDK (depending on your language choice)
- GitHub Copilot access
- [Git CLI](https://git-scm.com/install/)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- [GitHub MCP](https://github.com/mcp/github/github-mcp-server)
- [Mermaid extension](https://marketplace.visualstudio.com/items?itemName=MermaidChart.vscode-mermaid-chart) for VS code

## Workshop Map

> **Two-Track Design**: Complete the **Mandatory Track** first (~50 min) — it covers every SDLC phase end-to-end with no gaps. Then pick any **Optional** exercises based on time and interest. Optional exercises are self-contained; no mandatory exercise depends on them.

---

### 🔵 Mandatory Track (~55 minutes)

These exercises form the core SDLC journey. Each builds directly on the previous one and introduces a distinct GitHub Copilot feature.

| # | Exercise | Copilot Feature | Duration |
|---|----------|----------------|----------|
| 005 | [Setup & Custom Agents](workshop/exercise-005-setup-agents.md) | Custom Agents (`.agent.md`) | 5 min |
| 006 | [Generate BRD](workshop/exercise-006-brd.md) | BRD Custom Agent | 4 min |
| 007 | [Generate TSD](workshop/exercise-007-tsd.md) | TSD Custom Agent | 4 min |
| 008 | [Generate FRD](workshop/exercise-008-frd.md) | FRD Custom Agent | 4 min |
| 009 | [Custom Instructions](workshop/exercise-009-custom-instructions.md) | `.instructions.md` | 3 min |
| 010 | [Plan Mode – Implementation Plan](workshop/exercise-010-plan-mode.md) | Plan Mode | 4 min |
| 011 | [Create Implementation Prompt File](workshop/exercise-011-implementation-prompt.md) | Prompt Files | 3 min |
| 012 | [Build APIs with Local Agent](workshop/exercise-012-api-local-agent.md) | Local (Default) Agent | 5 min |
| 013 | [Design & Scaffold the UI](workshop/exercise-013-ui-design.md) | Local Agent — UI Scaffolding | 5 min |
| 014 | [Unit & Functional Tests](workshop/exercise-014-testing.md) | Local Agent + Prompt File | 5 min |
| 015 | [Security Review](workshop/exercise-015-security.md) | Security Prompt File | 4 min |
| 016 | [Build & Debug](workshop/exercise-016-build-debug.md) | Local Agent + Terminal | 5 min |

> **Why these 12?** They cover every key Copilot feature — Custom Agents → Prompt Files → Plan Mode → Local Agent → Testing → Security → UI Scaffolding — mirroring a real end-to-end SDLC from requirements to a running, full-stack application.

---

### 🟡 Optional Track (~30 minutes — pick any, in any order)

These exercises are self-contained. No mandatory exercise depends on them. Complete them if time allows, or revisit them after the workshop.

| # | Exercise | Copilot Feature | Duration | Best After |
|---|----------|----------------|----------|------------|
| 017 | [Create GitHub Issues via MCP](workshop/exercise-017-github-issues.md) | GitHub MCP + Prompt File | 5 min | Ex 011 |
| 018 | [Background Agent Task](workshop/exercise-018-background-agent.md) | Background Agent | 3 min | Ex 012 |
| 019 | [Context Map Skill](workshop/exercise-019-context-map.md) | Skills (`SKILL.md`) | 4 min | Ex 012 |
| 020 | [Database & SQL / PL/SQL](workshop/exercise-020-database-sql.md) | Local Agent + Instructions | 5 min | Ex 019 |
| 021 | [IaC & CI/CD](workshop/exercise-021-iac-cicd.md) | Custom Agent + Prompt File | 5 min | Ex 016 |

> **Note on Ex 017**: Requires a GitHub repository and a Personal Access Token with `repo` and `issues` scopes. Skip if GitHub MCP is not pre-configured in your environment.
> **Note on Ex 020**: References the context map from Ex 019. If you skip Ex 019, remove the `#context-map.md` reference from the prompts before sending.

---
> The workshop has been tested with the following AI models on GitHub Copilot: `Claude Sonnet 4.6`,`GPT-5.3-codex`. Results may vary with different models. If you encounter issues, try switching to one of these models in your Copilot settings.

> **Note:** Complete **Mandatory** exercises in order (each artifact feeds the next). **Optional** exercises can be done in any order after their recommended prerequisite, or revisited after the workshop.

## Workspace Structure After Workshop

```
SDLC2/
├── req.md                          ← Starting requirement (provided)
├── doc/
│   ├── brd.md                      ← Generated in Exercise 006
│   ├── tsd.md                      ← Generated in Exercise 007
│   └── frd.md                      ← Generated in Exercise 008
├── .github/
│   ├── copilot-instructions.md     ← Created in Exercise 009
│   ├── agents/
│   │   ├── brd.agent.md            ← Created in Exercise 005
│   │   ├── tsd.agent.md            ← Created in Exercise 005
│   │   ├── frd.agent.md            ← Created in Exercise 005
│   │   └── devops.agent.md         ← Created in Exercise 021
│   └── prompts/
    ├── implementation-plan.prompt.md  ← Created in Exercise 011
        ├── github-issues.prompt.md        ← Created in Exercise 017
        └── security-review.prompt.md      ← Created in Exercise 015
├── .github/skills/context-map/     ← Created in Exercise 019
├── src/                            ← API code created in Exercise 012+
├── ui/                             ← Frontend scaffolded in Exercise 013
├── tests/                          ← Tests created in Exercise 014
├── db/                             ← SQL scripts created in Exercise 020
└── infra/                          ← IaC scripts created in Exercise 021
```

---

## Key GitHub Copilot Features Covered

| Feature | Description |
|---------|-------------|
| **Custom Agents** | Scoped AI personas with tool restrictions and domain prompts |
| **Plan Mode** | Pre-execution planning before Copilot takes action |
| **Local Agent** | Default interactive coding agent in VS Code |
| **Background Agent** | Runs long tasks asynchronously while you work |
| **Prompt Files** | Reusable, parameterized prompt templates (`.prompt.md`) |
| **Instructions** | Always-on context injected into every Copilot conversation |
| **Skills** | On-demand workflow bundles loaded from `SKILL.md` |
| **GitHub MCP** | Model Context Protocol server for GitHub integration |
| **UI Scaffolding** | Generating full-stack frontend components from FRD use cases and live API routes |

---

## Getting Started

1. Clone the repository:
   ```
   git clone https://github.com/CanarysAutomations/E2E-AI-SDLC-3Hour-Workshop.git
   ```
2. Open the cloned repository in VS Code
3. Ensure **GitHub Copilot Chat** extension is installed and signed in.
4. Open the Copilot Chat panel (`Ctrl+Alt+I`)
5. Start with [Exercise 001](workshop/exercise-001-installing-github-copilot.md)

---

> **Instructor Note**: Each exercise has a `> Instructor Guide` section visible only in the markdown source. Exercises are designed so attendees never need to copy code — they copy **prompts** and let Copilot generate the output.
