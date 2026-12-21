# مقتطف يُلصق في ملف CLAUDE.md في جذر المشروع

هذا المقتطف مهم لأن `CLAUDE.md` يُقرأ في بداية كل جلسة ويبقى بعد ضغط المحادثة، بينما المهارة تُحمّل عند استدعائها. الصقه كما هو في نهاية ملف `CLAUDE.md` الموجود في جذر مشروع التطبيق، أو أنشئ الملف بهذا المحتوى إذا لم يوجد.

```markdown
## Project continuity (do not forget)

- The source of truth for this project is `.claude/project-state/STATE.md`
  plus `.claude/project-state/DECISIONS.md`, not the conversation history.
- At the start of every session, and after any compaction, read those two
  files before doing work. Verify them against the actual project files
  (and `git status`). If they disagree with the project, report the
  conflict to the user before changing anything.
- Never redo completed work and never change a locked decision without
  the user's explicit approval in the current conversation.
- After each completed phase, approved decision, or before ending a
  session, update STATE.md (keep it under ~150 lines) and append new
  decisions to DECISIONS.md. Never delete earlier decision entries.
- Before /compact or /clear, checkpoint first.
- Reply to the user in Arabic, concisely: where work stopped, what is done,
  the next step. Do not repeat the full history.
- Never store passwords, API keys, or tokens in the state files.

## Compact instructions

When compacting, preserve: the exact stopping point, all locked decisions
and the user's explicit instructions, completed and verified work, files
changed, test results, blockers, and the next 3 steps. Drop exploratory
discussion, repeated explanations, and long logs. After compaction, re-read
`.claude/project-state/STATE.md` and `DECISIONS.md` before continuing.
```
