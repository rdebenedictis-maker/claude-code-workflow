# Plan → review → run

For any change that is larger than a quick edit (a new tool, a reorganised folder, a publication, a multi-step process), work happens in three separate moves, and the middle one belongs to a person.

```
write-plan  ──►  human review  ──►  run-plan
 (agent)        (decisions,          (agent: steps, checks,
                 corrections, go)     deviations, status)
```

## 1. Write the plan

The agent researches first: it reads the files involved, checks what tools are installed, measures sizes, looks for things that could go wrong. Then it writes a plan to `plans/YYYY-MM-DD-short-name.md` and changes nothing else.

A good plan contains:

- **Goal**: the result in two or three sentences, and why it matters.
- **Context**: what exists today, with the facts found during research (paths, sizes, versions, risks).
- **Decisions**: every choice made, with its reason. This section grows during review.
- **Steps**: in order, each with the actions to take and **the check that proves it worked**.
- **Open questions**: what only the person can decide, each with a recommended default.
- **Success criteria**: how anyone can tell, afterwards, that the job is done.

The [`write-plan`](../skills/write-plan/SKILL.md) skill produces this structure; [`example-plan.md`](../examples/example-plan.md) is a real one.

## 2. Review: the checkpoint

The person reads the plan and answers the open questions. Each answer is written into the **Decisions** section as it arrives, so the plan stays the single source of truth. For example:

> 1. **Updates on request, not scheduled.** A daily job can be added once the manual flow has been tested.
> 2. **The temp folder is included** in the backup: it holds working tools that have no other home yet.

Nothing runs until the person says go. This is the cheapest moment to change course: a wrong plan costs a few minutes of reading, a wrong execution costs an afternoon of undoing.

## 3. Run the plan

The agent executes the steps in order and runs each step's check before moving on. When reality differs from the plan, it adapts if the intent is clear and **writes the deviation down**; if the intent is not clear, it stops and asks. For example:

> 3. **A system trash folder was excluded** from the backup: found during staging, it held deleted items managed by the tool itself. Not foreseen in the plan.

At the end it walks through the success criteria, marks the plan **Done**, and appends **Execution record**: what was done and where reality differed from the plan. The [`run-plan`](../skills/run-plan/SKILL.md) skill does this.

## When not to use it

A typo, a one-line fix, a question: just do it. The loop earns its cost when the work touches several files, cannot be fully undone, or will be read by someone else later.
