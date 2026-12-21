---
name: project-continuity
description: Preserve continuity for the user's large app projects across long Claude conversations, context compaction, and new sessions. Use when the conversation is getting long, before /compact or /clear, before switching chats, when resuming previous work, when the user'says not to forget earlier instructions or decisions, or when checkpointing project state. Creates and maintains a short project state file, a locked-decisions log, and a precise resume handoff without reloading the whole conversation.
---

# Project Continuity

Protect the work from context loss. The conversation is temporary; the project files are the source of truth.

Respond to the user in the language the user writes in. Keep replies concise: state what was saved, where work stopped, and the next step. Do not repeat the full history back to him.

## Core rule

Never rely only on conversation memory for a large project. Maintain these files in the project root when file access is available:

```text
.claude/project-state/STATE.md       # short current state, target under 150 lines
.claude/project-state/DECISIONS.md   # append-only locked decisions
.claude/project-state/HANDOFF.md     # latest resume brief for a new session
```

If file access is not available (for example, a plain chat), produce the same content as a downloadable/copyable Markdown block and tell the user exactly where to save it. Never claim a file was saved unless the write succeeded.

Never store passwords, API keys, tokens, private keys, or personal secrets in these files. Refer to a secret only by where it is stored.

## Modes

Use the mode the user asks for. If he gives no mode, choose by situation: long conversation or before switching = `checkpoint`; new session = `resume`; uncertainty about what is true = `audit`.

### 1. checkpoint

Create or update the state files now. Capture only what is needed to continue safely:

1. **Project and goal** — one or two lines.
2. **Current phase and exact stopping point** — the last thing done and the precise place work stopped.
3. **Completed and verified** — only items actually finished; note how each was verified (test, build, screenshot, the user's approval). Mark anything unverified as unverified.
4. **In progress** — partially done work, including half-finished edits.
5. **Next steps** — the next 1–3 concrete actions, in order.
6. **Locked decisions** — choices the user approved that must not be changed, redesigned, or re-asked without his explicit approval. Quote his critical instructions briefly and exactly where wording matters.
7. **Rejected options** — approaches already tried or refused, and why, so they are not repeated.
8. **Files changed** — paths only, plus one short note per file. Do not paste code.
9. **Commands and results** — test/build/run commands and their outcomes. Summarize logs; keep only the decisive error lines.
10. **Blockers and open questions** — what is waiting on the user or on an external reply.
11. **Do not touch** — files, features, designs, or settings that must not be altered.
12. **Acceptance criteria** — how the user will judge the current phase done.

Rules for writing the checkpoint:

- Separate **facts**, **decisions**, and **assumptions**. Never present a guess as a fact.
- If two instructions conflict, record both, mark the conflict, and ask the user which one wins. Do not silently pick one.
- Keep `STATE.md` short enough to reload cheaply. Move detail into `DECISIONS.md` or link to project files instead of copying them.
- Append to `DECISIONS.md`; never rewrite or delete earlier decisions. If a decision changes, add a new dated entry saying what it replaces.
- Date every checkpoint entry.
- Before overwriting `STATE.md` or `HANDOFF.md`, keep the previous version recoverable (for example `STATE.prev.md`) unless version control already covers it.
- After saving, verify by re-reading the files, then report in Arabic: what was saved, the exact stopping point, and the next step.

### 2. resume

At the start of a new session or after compaction:

1. Read `STATE.md`, `HANDOFF.md`, and the latest entries of `DECISIONS.md` before doing any work.
2. Verify the state against reality: check the actual files, and in a code project check `git status` and recent changes. The repository wins over the notes if they disagree; report the disagreement instead of guessing.
3. Do not redo completed work, do not redesign locked decisions, and do not re-ask questions the user already answered.
4. Reply briefly in Arabic with: where work stopped, what is already done, the next step you will take, and any conflict or missing information. Then continue the next step unless the user directs otherwise.
5. If the state files do not exist, say so plainly and run `checkpoint` from what can be verified in the project and conversation.

### 3. audit

When the user fears something was forgotten or changed:

1. Compare `STATE.md` and `DECISIONS.md` against the current project files and recent changes.
2. List: decisions still respected, decisions possibly violated, completed items missing from the state, and stale or contradictory entries.
3. Propose corrections; apply them only after the user approves, except for purely additive checkpoint updates.

### 4. compact-brief

When the user is about to run `/compact`, or the context is nearly full:

1. Run `checkpoint` first.
2. Give him this exact instruction to use, filled with the current focus:

```text
/compact Preserve: the exact stopping point, all locked decisions and the user's explicit instructions, completed and verified work, files changed, test results, blockers, and the next 3 steps. Drop exploratory discussion, repeated explanations, and long logs. The files .claude/project-state/STATE.md and DECISIONS.md are the source of truth after compaction.
```

3. After compaction, run `resume` before continuing work.

## When to checkpoint without being asked

Proactively checkpoint, and tell the user you did, when any of these happen:

- A phase, screen, feature, or milestone is completed or approved.
- the user gives a new standing instruction or approves/rejects a design or technical choice.
- The conversation has grown long, Claude warns about context, or `/context` shows the window mostly full (suggest checkpointing around 60% and compacting or starting fresh around 75%, always after a checkpoint).
- Before any risky, large, or hard-to-reverse change.
- Before ending a work session.

Do not checkpoint after every small message; that wastes tokens. Milestones and decisions are the trigger.

## Token-saving rules

- Load only the state files and the specific project files needed for the current step. Do not re-read the whole project or paste long logs, code, or history into replies.
- Summarize tool output; keep exact error lines, file paths, and numbers.
- Keep `STATE.md` under roughly 150 lines. If it grows beyond that, compress completed history into a few lines and move detail to `DECISIONS.md`.
- Prefer one clear question over a long list when the user must decide.
- Never let brevity remove a locked decision, a warning, or an exact instruction.

## Quality rules

- A checkpoint records reality; it does not improve it. Do not mark work done, tested, or approved unless it truly is.
- After resuming, verify before building on earlier work: run the relevant test/build or inspect the relevant screens/files when the next step depends on them.
- If the state files and the project disagree, stop and surface the conflict before making changes that could damage existing work.
- Changing a locked decision requires the user's explicit approval in the current conversation.
