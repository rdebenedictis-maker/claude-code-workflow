# Handoffs

An agent session has a finite context. Long research, dozens of files read, hours of back-and-forth: eventually the session gets slow, expensive and forgetful. The fix is not to push on, but to hand off.

## When

- At the end of a working day or a major block of work.
- After heavy research, before starting the next phase.
- When the context usage climbs faster than the work is progressing.

**Start the next session fresh from the handoff; do not resume the heavy one.** A resumed session drags its whole history along; a fresh one starts with only what matters.

## What a handoff contains

A file next to the work, for example `plans/YYYY-MM-DD-handoff-topic.md`:

1. **State**: what is done, what is in progress, what is blocked, with dates.
2. **Decisions taken**, with their reasons, so they are not reopened.
3. **The next step**, concrete enough to start on without asking.
4. **Files to read first**, with full paths, and which one is the source of truth.
5. **Traps**: what went wrong or nearly did, and how to avoid it.
6. **The restart prompt**: a ready-to-paste message for the new session.

## The restart prompt goes in the chat too

The prompt is saved at the end of the handoff file **and** written in the agent's reply, complete, in a code block, ready to copy. A prompt that lives only inside a file is a prompt someone has to go and find.

A restart prompt names the role, the files to read in order, the immediate next step, and any rule that must survive the restart (tone of address, language, what needs confirmation). Rules not restated tend to get lost: a formal restart prompt can make the new session drop an informal register agreed months ago.

## Several sessions working together

When two sessions collaborate (say, one drafting and one supporting), their names change at every restart. The session that restarts announces its new name to the other one straight away, and the restart prompt says so explicitly. If it is not clear which session is the other one, ask the person rather than guess: a message sent to the wrong session is worse than no message.
