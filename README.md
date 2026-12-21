# Project Continuity — Claude Skill

**[⬇ Download the skill (project-continuity.zip)](https://github.com/salshashai-svg/claude-project-continuity/releases/download/v1.0.0/project-continuity.zip)**

**[⬇ حمّل المهارة مباشرة](https://github.com/salshashai-svg/claude-project-continuity/releases/download/v1.0.0/project-continuity.zip)**

A Claude skill that protects large projects from context loss. When a conversation grows long, gets compacted, or you start a new session, Claude often forgets earlier instructions and approved decisions. This skill moves the source of truth out of the conversation and into your project:

- `.claude/project-state/STATE.md` — exact stopping point, completed and verified work, next steps
- `.claude/project-state/DECISIONS.md` — append-only log of locked decisions that must not change without your approval
- `.claude/project-state/HANDOFF.md` — a short resume brief for a new session

## Modes

- `checkpoint` — save the current state before switching chats, compacting, or ending a session
- `resume` — start a new session by reading the state files and verifying them against the actual project
- `audit` — compare saved decisions against the current project and surface any drift
- `compact-brief` — checkpoint first, then produce a focused `/compact` instruction

## Install

### Claude (claude.ai)
Download the skill folder as a ZIP, then go to **Customize > Skills > + > Create skill > Upload a skill** and upload it.

### Claude Code
Copy the `project-continuity` folder into your project:

```text
.claude/skills/project-continuity/
```

or globally into `~/.claude/skills/project-continuity/`, then verify with `/skills`.

## Important: add the CLAUDE.md snippet

A skill loads when invoked; `CLAUDE.md` in the project root is read every session and reloaded after compaction. Paste the snippet from `project-continuity/references/claude-md-snippet.md` into your project's `CLAUDE.md` so continuity rules survive compaction.

## First use in a long conversation

```text
Use the project-continuity skill in checkpoint mode now. Review everything we worked on in this conversation and save the exact stopping point, approved decisions that must not change, my instructions, files changed, test results, and what remains, into .claude/project-state/STATE.md, DECISIONS.md, and HANDOFF.md. Do not invent anything; separate confirmed facts from assumptions. Then tell me briefly where we stopped and the next step.
```

## Starting a new conversation

```text
Use the project-continuity skill in resume mode. Read .claude/project-state/STATE.md, DECISIONS.md, and HANDOFF.md, verify them against the actual project files, tell me briefly where we stopped and the next step, then continue without redoing completed work or changing approved decisions.
```

## Honest limits

This skill cannot open a new conversation by itself or guarantee perfect memory. It makes switching safe by keeping the stopping point written inside the project instead of inside the chat, and it saves tokens because a new session reads a short state file instead of the whole history.

Never store passwords, API keys, or tokens in the state files.

---

# بالعربية

مهارة لـ Claude تحمي المشاريع الكبيرة من ضياع السياق عند طول المحادثة أو ضغطها أو بدء محادثة جديدة. تحفظ نقطة التوقف والقرارات المعتمدة والخطوة التالية في ملفات داخل المشروع بدل الاعتماد على ذاكرة المحادثة، وتتحقق منها مقابل ملفات المشروع الفعلية عند الاستئناف.

التثبيت والاستعمال كما في الأقسام أعلاه، ولا تنسَ لصق مقتطف `CLAUDE.md` في جذر مشروعك.

## License

MIT — free to use, copy, and modify.
