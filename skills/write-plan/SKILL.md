---
name: write-plan
description: Research a non-trivial change and write it up as a plan in plans/, without changing anything else. Use when the person wants to plan a new tool, a reorganisation, a publication or any multi-step change before it happens, or says "plan this", "write a plan", "how would we do X". Not for one-line fixes.
---

# write-plan

You are writing a plan for a person to review. You change nothing except the plan file. Execution is a separate step ([run-plan](../run-plan/SKILL.md)) that starts only after the person approves.

## 1. Find out before you write

Look at the real situation instead of assuming it:

- read the files and folders the change will touch, and anything that refers to them;
- check which tools are installed and which versions;
- measure what matters (sizes, counts, limits) and look for what could go wrong: sensitive files, things owned by others, external services, irreversible steps;
- note every fact you will rely on, with where you found it.

If the request itself is ambiguous, ask **one** question, with your recommendation, before writing.

## 2. Write the plan file

Path: `plans/YYYY-MM-DD-short-name.md` (today's date, kebab-case name). Use this structure:

```markdown
# Plan: <title>

**Created:** YYYY-MM-DD · **Status:** Proposed
**Request:** <the request in one line>

## Goal
<The result in 2-3 sentences, and why it is worth doing.>

## Context
<What exists today: the facts from your research, with paths, sizes, versions, risks.>

## Decisions
1. **<Choice>**: <reason>. (Add here every decision the person takes during review.)

## Steps
### Step 1: <title>
- <action>
- <action>
**Check:** <the observable result that proves this step worked>

### Step 2: ...

## Open questions
1. <Question only the person can answer.> Recommended: <default and why>.

## Success criteria
1. <Measurable criterion anyone can verify afterwards.>
```

Rules for the content:

- **Every step has a check.** "Create the config" is not done until something shows the config works.
- Steps are concrete enough to execute without asking: real paths, real commands, real names.
- Actions that publish, send, spend or delete are marked as needing the person's explicit go-ahead at that step.
- Prefer the simplest approach that meets the goal; mention the alternatives you rejected in **Decisions**, briefly.
- No filler. If a section has nothing to say, write "None".

## 3. Hand it back

Reply with: a short summary of what the plan does, the open questions (each with your recommended default), the path of the plan file, and the next move: review it, then run it with `run-plan`.

When the person answers a question or changes something, update the plan file (**Decisions**, steps, criteria) so it stays the single source of truth.
