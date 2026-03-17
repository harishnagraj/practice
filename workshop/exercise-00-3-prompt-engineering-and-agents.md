# Exercise 00.3 — Prompt Engineering Workshop

**Duration**: 5 minutes | **Goal**: Learn the four pillars of strong prompts.

---

## Background

**Prompt engineering** is writing clear, structured instructions to get better AI responses.

- Weak prompts = vague answers → rework needed
- Strong prompts = actionable answers → production-ready code

This workshop helps you to build strong prompts using four pillars and two practical techniques.

---

## The Four Pillars

| Pillar | Purpose | Example |
|--------|---------|---------|
| **Clarity** | Who you are + role intent | "You are a senior backend developer…" |
| **Context** | Framework, language, environment | "…building REST API in Node.js with Express…" |
| **Content** | Exact what, not generic | "…create GET /api/users/:id endpoint…" |
| **Specificity** | Rules, error codes, limits | "…validation, 404 on missing, 3 tests." |

Clarity + Context = understandable. Content + Specificity = actionable.

---

### Open Copilot Chat in Ask Mode
1. Open Copilot Chat: Ctrl+Alt+I (Windows/Linux) or Cmd+Option+I (macOS).
2. In the mode selector, choose Ask.
3. Keep Ask mode for all prompts in this exercise.

## Build Strong Prompts: Weak → Better → Strong

### Prompt 1 — Weak:
```
Write an API endpoint to fetch user data.
```

### Prompt 2 — Better (add clarity + context):
```
You are a senior backend developer building REST API in Node.js with Express.
Create a GET endpoint that returns id, name, and email.
```

### Prompt 3 — Strong (all four pillars):
```
You are a senior backend developer building REST API in Node.js with Express.
Create GET /api/users/:id endpoint returning id, name, email.
Include: input validation, return 404 if missing, JSDoc comments, 3 Jest tests.
```

**Practice**: Try each prompt. Notice clarity + context + content + specificity increase progressively.

---

## Two Prompting Techniques

**Technique 1 — Progressive Disclosure:**
```
You are a Python developer. Write password validation function.
```
Follow-up: `Now add: min 8 chars, 1 uppercase, 1 number, 1 special char.`
Follow-up: `Add 5 pytest test cases.`

**Technique 2 — Output Specification:**
```
You are a DevOps Engineer. Compare REST vs GraphQL.
Output: markdown table, columns: Feature | REST | GraphQL | Best for. Keep 2-3 words per cell.
```

---

## Key Takeaways

- All four pillars together make production-ready prompts.
- Progressive disclosure: start simple, refine with follow-ups.
- Specify output format to prevent vague responses.
- Weak prompts skip one or more pillars.

---

**Next**: [Exercise 01 — Setup and Create Custom Agents](exercise-01-setup-agents.md)

