---
name: handover
description: "Write a paste-ready handover prompt so another agent, thread, or tool (a new session, Codex, T3, a ChatGPT agent, a remote box) can pick up the work cold: goal, why, verified current state, files and commands, open decisions, done criteria, and limits. Optionally saves it to a file or puts it in a calendar event so the user can start later. Use for /handover, 'write a detailed prompt for another agent', 'context handover for the other thread', 'hand this over to ChatGPT', or 'add this context to my calendar'."
---

# Handover

The next agent knows only what the handover says. A good one lets it start work in its first turn without asking anything, and without redoing what this session already found.

**Done when:** the user has one self-contained prompt they can paste, and every fact in it is something this session verified.

## 1. Gather the state (verify, do not recall)

Read the current state instead of writing it from memory, because a stale SHA or a wrong "done" sends the next agent the wrong way:
- Repo path, branch, latest commit SHA, and whether the working tree is clean.
- Open PRs and their CI state; linked issue keys.
- What is done (with evidence), what is not done, and what was tried and failed (so it is not tried again).
- Decisions already made by the user, in their words.

## 2. Write the prompt

Use this shape. Leave out any section that is empty, and keep the whole prompt as short as it can be while still standing alone:

```markdown
# <task in one line>

## Goal
<the outcome, and why it matters to the user or customer>

## Current state
- Repo: <path>, branch <name> at <short SHA> (<clean | uncommitted changes in ...>)
- Done: <item> (<evidence: PR, check, file>)
- Not done: <item>
- Tried and failed: <approach> (<why it failed>)

## Where to look
- <file or folder>: <why it matters>
- Run: `<command>` to <what it shows>

## Decisions already made
- <decision> (the user's words: "<short quote>")

## Open questions
- <question only the user can answer, or that the next agent must investigate>

## Done when
- <checkable criterion>

## Limits
- <what needs approval, what not to touch, budget or time limits, standing authority if any>
```

Match the target: for a tool without repo access (a ChatGPT agent, a browser agent), include the needed code or text excerpts directly instead of paths, and state what it cannot reach.

## 3. Deliver it where the user wants

- **Default:** one fenced code block in the reply, ready to copy.
- **File:** write it to a path the user names, or `docs/handovers/<date>-<slug>.md` if they want it in the repo.
- **Calendar:** when the user asks, create one event on their own calendar with the prompt in the description, at the time they choose. Ask only for the time if they did not give one.
- **Another session or agent:** start it with the prompt as its brief when the user asks for that, using the runtime's session or subagent tool.

## Rules

- Put no secrets, tokens, passwords, or customer personal data in the handover; point to where they live instead. A handover gets pasted into other tools and calendars.
- State only what this session verified. Mark anything unverified as `unverified`.
- Name the user's decisions as theirs, so the next agent does not reopen them.
