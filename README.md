# Claude Skills by Saeed — مهارات Claude

Two free Claude skills for building projects without losing context or quality:

1. **Project Continuity** — never lose your stopping point, approved decisions, or next step when a conversation grows long or a new session starts.
2. **Constructive Critic (النقد البنّاء)** — Claude debates itself (advocate / critic / judge) before every meaningful step, so weak ideas and hidden risks are caught before they become expensive.

**[⬇ Download Project Continuity](https://github.com/salshashai-svg/claude-project-continuity/releases/download/v1.0.0/project-continuity.zip)** · **[⬇ Download Constructive Critic](https://github.com/salshashai-svg/claude-project-continuity/releases/download/constructive-critic-v1.0.0/constructive-critic.zip)**

**[⬇ حمّل مهارة استمرارية المشروع](https://github.com/salshashai-svg/claude-project-continuity/releases/download/v1.0.0/project-continuity.zip)** · **[⬇ حمّل مهارة النقد البنّاء](https://github.com/salshashai-svg/claude-project-continuity/releases/download/constructive-critic-v1.0.0/constructive-critic.zip)**

---

# Project Continuity — Claude Skill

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

---

# Constructive Critic — النقد البنّاء

**[⬇ Download Constructive Critic](https://github.com/salshashai-svg/claude-project-continuity/releases/download/constructive-critic-v1.0.0/constructive-critic.zip)**

A Claude skill that makes Claude debate itself before building: an **advocate** argues the strongest case for the step, a **critic** attacks it constructively (wrong problem, simpler path, UX confusion, edge cases, security, cost, maintenance, reversibility), and a **judge** delivers a verdict — proceed, proceed with changes, pause and ask, or do not proceed — before anything is executed. The debate scales to the stakes, so small steps stay fast and important decisions get challenged properly. It works for any project, and pairs with Project Continuity: critique the step, then record the decision so it is never re-debated or forgotten.

Install the same way: upload `constructive-critic.zip` in Claude via **Customize > Skills > Upload a skill**, or copy the `constructive-critic` folder into `.claude/skills/` for Claude Code. Paste the snippet from `constructive-critic/references/claude-md-snippet.md` into your project's `CLAUDE.md` to make the critique an always-on habit.

مهارة تجعل Claude يناقش نفسه قبل تنفيذ أي خطوة مهمة: مؤيّد يعرض أقوى حجة، وناقد يهاجم الفكرة بنقد بنّاء، وحكم يقرر قبل التنفيذ. تعمل على أي مشروع، وتتكامل مع مهارة استمرارية المشروع.

## License

MIT — free to use, copy, and modify.
