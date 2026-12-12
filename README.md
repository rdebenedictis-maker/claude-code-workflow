# claude-code-workflow

A working method for doing real work with Claude Code: writing, research, publishing, automation. Not only code.

AI agents fail in predictable ways. They guess silently instead of asking. They do more than was requested. They declare work finished without checking it. They lose the thread between sessions. This repository collects the habits that counter each of those failures. They were refined over months of producing a book series in three languages and of bringing generative AI into a company's daily processes.

## The method in brief

1. **[Principles](principles.md)**: seven rules. Name the assumptions and ask one question at a time. Do the smallest thing that works. Change only what was asked. Turn requests into checks. Verify as if someone else did the work. Leave irreversible decisions to people. Leave a trail.
2. **[Plan → review → run](workflow/plan-review-run.md)**: larger changes are planned first, reviewed by a person, then executed step by step, with every decision and deviation written into the plan.
3. **[Verification](workflow/verification.md)**: two independent methods for every number, regression tests against known results, and suspicion of checks that pass too easily.
4. **[Handoffs](workflow/handoffs.md)**: how to end a long session so a fresh one can pick it up cold.
5. **[Memory](workflow/memory.md)**: how to keep the agent's persistent notes short, true and useful.

## What's here

```
principles.md                  the seven rules, each with the mistake it prevents
workflow/                      the processes: plan-review-run, verification, handoffs, memory
skills/write-plan/SKILL.md     skill: research a change and write a reviewable plan
skills/run-plan/SKILL.md       skill: execute an approved plan, check each step, record deviations
examples/example-plan.md       a real plan (anonymised), from first draft to implementation notes
examples/CLAUDE.md.example     a short global-instructions file that applies the method
```

## Using the skills

Copy the two folders into your skills directory:

```sh
cp -r skills/write-plan skills/run-plan ~/.claude/skills/
```

Then ask Claude Code to "write a plan for …", review the file it creates in `plans/`, answer its open questions, and ask it to "run the plan in plans/…".

## Credits

- The plan → run loop was inspired by the Claude Code videos of **Raffaele Gaito** ([youtube.com/@RaffaeleGaito](https://www.youtube.com/@RaffaeleGaito)), where I first met the idea of separating planning from execution.
- The working principles build on **Andrej Karpathy**'s observations on how language models go wrong when they work on real tasks, as collected in [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills).

All text in this repository is original: no text from these sources is reproduced. The method has since grown in its own direction (decisions and deviations recorded in the plan, verification by independent methods, handoffs, memory rules) through daily use.

## License

[CC BY 4.0](LICENSE) © 2026 Renato De Benedictis. You may share and adapt this material for any purpose, with attribution.
