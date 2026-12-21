# STATE.md template

Copy this structure into `.claude/project-state/STATE.md`. Keep it short.

```markdown
# Project State — <project name>
Last checkpoint: <date and time>

## Goal
<One or two lines: what is being built and for whom.>

## Current phase and exact stopping point
<Phase name. The last thing done. The precise place work stopped.>

## Completed and verified
- <Item> — verified by <test/build/screenshot/the user approval>.
- <Item> — done but NOT yet verified.

## In progress
- <Partially finished work, including half-finished edits.>

## Next steps (in order)
1. <Next concrete action.>
2. <Following action.>
3. <Following action.>

## Locked decisions (do not change without the user's approval)
- <Decision> — approved <date>. <Exact wording if it matters.>

## Rejected options (do not repeat)
- <Option> — rejected because <reason>.

## Files changed
- `path/to/file` — <one short note>.

## Commands and results
- `<command>` — <passed/failed, decisive line only>.

## Blockers and open questions
- <Waiting on the user / waiting on external reply / unknown.>

## Do not touch
- <Files, features, designs, or settings that must not be altered.>

## Acceptance criteria for this phase
- <How the user will judge this phase done.>

## Assumptions (not confirmed)
- <Anything guessed rather than verified.>
```

# DECISIONS.md entry format

Append only. Never edit or delete old entries.

```markdown
## <date> — <short title>
Decision: <what was decided, in the user's words where possible.>
Reason: <why, if stated.>
Replaces: <earlier decision, if this changes one; otherwise "none".>
```

# HANDOFF.md template

```markdown
# Handoff — <project name>
Written: <date and time>

Read `.claude/project-state/STATE.md` and the latest entries in
`.claude/project-state/DECISIONS.md` before doing anything.
Verify them against the actual project files (and `git status` in a code
project). Do not redo completed work. Do not change locked decisions
without the user's explicit approval. Reply briefly:
where work stopped, what is done, and the next step. Then continue.

Exact stopping point: <...>
Next step: <...>
Watch out for: <conflicts, blockers, do-not-touch items.>
```
