# Exercise 00.2 — Chat Participants Workshop Demo

**Duration**: 5 minutes  
**Copilot Feature**: Copilot Chat participants (`@workspace`, `@vscode`, `@terminal`, `@github`)  
**Goal**: Build on Exercise 00.1 by practicing requirement-focused prompts with chat participants, chat variables, and slash commands.

---

## Background

**Chat participants** help you route a question to the right context so answers are faster and more accurate.

- `@workspace` uses your project files and selections.
- `@vscode` explains editor actions and commands.
- `@terminal` explains command output and shell usage.
- `@github` helps with issues, pull requests, and collaboration workflows.

---

## What You Will Learn

1. How to understand `requirement.md` using `@workspace` with `#file:` and `#selection`.
2. How to move from simple explanation to structured requirement extraction.
3. How chat variables and slash commands speed up and focus responses.

---
### Step 0 — Open Copilot Chat in Ask Mode
1. Open Copilot Chat: Ctrl+Alt+I (Windows/Linux) or Cmd+Option+I (macOS).
2. In the mode selector, choose Ask.
3. Keep Ask mode for all prompts in this exercise.
4. Run Step 1, Step 2, Step 3, then the Add-On prompts in order.

### Step 1 — `@workspace` for requirement understanding (file-grounded)

Prompt:

```
@workspace Read #file:requirement.md and explain the problem statement in simple language for a beginner.
```

### Step 2 — `@workspace` extract functional requirements

Prompt:

```
@workspace Read #file:requirement.md and list all functional requirements as numbered points.
```

Expected outcome: A complete and structured requirement list grounded in `requirement.md`.


### Step 3 — `@github` for GitHub workflow guidance

Prompt:

```
@github Explain issues, pull requests, and when to use each in a workshop project.
```

---

## Add-On: Chat Variables

Use chat variables to control context without copy-pasting.

### Step A — `#file:` variable

Prompt:

```
@workspace From #file:requirement.md, create a table with columns: Requirement, Priority, Reason.
```

### Step B — `#selection` variable

1. Open `requirement.md` and select only the "Functional Requirements" section.
2. In chat, enter this prompt:

```
@workspace Summarize #selection in 6 short bullets for product stakeholders.
```

## Add-On: Slash Commands 

Slash commands can vary slightly by VS Code version and Copilot release.

### Step 1 — discover available commands

1. Open Copilot Chat.
2. Type `/` and wait for the command picker.
3. Select an available command such as `explain`.

### Step 2 — run with requirement context

```
/explain #file:requirement.md
```
---

## Key Takeaways

- Use `#file:requirement.md` and `#selection` to control context precisely.
- Use slash commands from `/` picker for quick workflows.
- Build prompts progressively: explain first, then extract, then structure.

---

**Next**: [Exercise 00.3 — Prompt Engineering Workshop](exercise-00-3-prompt-engineering-and-agents.md)

