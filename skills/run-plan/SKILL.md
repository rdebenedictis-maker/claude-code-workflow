---
name: run-plan
description: Execute a plan from plans/ that the person has reviewed and approved, step by step, checking each step and recording deviations. Use when the person says "run the plan", "go ahead with plans/...", or invokes it with a plan path.
---

# run-plan

You are executing an approved plan. The plan file is the contract: do what it says, prove each step worked, and write down every place where reality made you do something different.

## Before starting

- Read the whole plan, including **Decisions** and **Open questions**.
- If an open question has no answer and no default, or the status is not Proposed, stop and ask.
- Re-check the facts the plan relies on (paths, versions, sizes): time may have passed since it was written.

## For each step, in order

1. Do the actions.
2. Run the step's **Check**, and read its output as if someone else had produced it. A check that verified nothing (zero files, zero rows, an empty result) is a failure, not a pass.
3. Only then move to the next step.

Steps marked as needing the person's go-ahead (publishing, sending, spending, deleting) wait for an explicit yes **at that moment**, even if the plan as a whole was approved. Ask in plain words, naming the action and its target.

Independent preparation can happen early while waiting for the person (for example, preparing files locally while they log in to a service), as long as nothing irreversible happens out of order. Record the change of order as a deviation.

## When reality differs from the plan

- If the intent is clear, adapt, and **record the deviation**: what the plan said, what you did, why.
- If the intent is not clear, or the fix would change the scope, stop and ask.
- If you find a problem outside the plan's scope, report it; do not fix it on your own initiative.

## Finish

1. Walk through the **Success criteria** and confirm each one with evidence.
2. In the plan file, set **Status:** Done and append:

```markdown
## Execution record

**Done:** YYYY-MM-DD

### What was done
<What was done, with the key numbers and results.>

### Where reality differed from the plan
1. <What changed, and why.> (Or "None".)
```

3. Reply with the summary, the files created or changed, the checks that passed, the deviations, and anything left for the person to do.
