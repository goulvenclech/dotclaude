---
description: Pick a project lead or supervisor conversation back up after a long break or a compaction. Re-read its skill and ledger, North star first, clean the ledger without asking, run its Status, then tell me what deserves my attention today.
argument-hint: [project slug or supervisor name]
disable-model-invocation: true
---

I am back after a break, and this conversation may have been compacted. Re-read from disk the skill this conversation runs (`~/.claude/skills/project-lead/SKILL.md` or `~/.claude/skills/supervisor/SKILL.md`), then its ledger. Follow the skill from here on, held to the ledger's North star. If the ledger has none, draft one and write it once I approve it. Clean nothing until it is written.

Then clean the ledger's Decisions, or a supervisor's Rules:

- Delete, with no history line, what repeats the North star or the workflow in `~/.claude` (`CLAUDE.md`, `writing-style.md`, the skills), and rules too vague to act on.
- Delete what is obsolete. A project lead first sends it to the history, as its skill says.
- Propose moving a rule that belongs in a repository's AGENTS.md or in the North star.
- Move state to where the skill keeps it.

Then run Status. Its report quotes each deleted line and ends on what deserves my attention today.

## Task

$ARGUMENTS
