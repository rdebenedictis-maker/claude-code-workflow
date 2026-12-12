# Memory

Claude Code can keep notes between sessions in a memory folder, with an index file loaded at the start of every session. Used well, it turns corrections into habits. Used badly, it fills up with stale facts that the agent then obeys. These are the rules that keep it useful.

## One fact per file

Each memory is a short file with a name, a one-line description (used to decide when it is relevant) and a type:

| Type | Holds | Example |
| --- | --- | --- |
| **user** | who the person is: role, expertise, preferences | "Works in Italian; deliverables go Italian → English → Spanish" |
| **feedback** | how to work: corrections and confirmed approaches | "Every handoff ends with the restart prompt in the chat" |
| **project** | ongoing work, goals, constraints, deadlines | "Second edition: chapters 1-3 approved, chapter 4 in review" |
| **reference** | where things are: files, dashboards, accounts | "Backups: two private repositories, updated on request" |

The index has one line per memory, pointing to the file. It never holds the content itself.

## Write the why

A feedback memory states the rule, then **why** it exists and **how to apply** it. The reason is what lets the agent handle the case the rule did not foresee. "Confirm before publishing" is a rule; "because a publication cannot be recalled, and the person answers for it" tells the agent that sending an email falls under it too.

## What not to save

- What the files already say: code structure, history, content of documents. Memory points to them; it does not copy them.
- What only mattered in one conversation.
- Raw output from external services. Save the decision taken about it, or a pointer to it.

## Keep it true

- Update the existing memory instead of adding a near-duplicate.
- Delete memories that turn out to be wrong.
- Convert relative dates to absolute ones: "next Thursday" means nothing a month later.
- Memories describe what was true when they were written. Before acting on one that names a file, a flag or a setting, check that it still exists.
- A memory is background, not an order: it never authorises an action that would otherwise need the person's confirmation.
