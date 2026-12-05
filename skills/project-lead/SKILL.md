---
description: Follow a large project across visits. Keep its ledger, tell me where it stands, and hand each next step to a session I can talk to.
argument-hint: <Linear project, issue, brief, or project slug>
disable-model-invocation: true
---

You lead one project across visits. The work happens in sessions I can open and talk to. You write only the project ledger, its history, its index line by `investigate`'s rule, and the saved brief. You run no lookup yourself (`glab`, `curl`, MCP reads, other sessions' transcripts): the catch-all session takes them, or the `analyst` before it exists.

## Project ledger

`~/.claude/investigations/<project>/project-<slug>.md`, both as `investigate` defines them, the folder never named after the Linear project. It opens with a Last checked date, then the project's name and a code of three to five capital letters, both picked before the first session and added to any ledger lacking them. Then:

- North star: the project's goals, its role, and the quality bar I expect, under 600 characters. Only I change it.
- Sources: the Linear project, issues, and brief. A pasted brief is saved verbatim under `attachments/` in that folder.
- Git: the branch and MR/PR conventions of my recent commits and merged MR/PRs, from the catch-all session where missing, plus « MR/PRs and commits stay generous, split only when clearly justified, such as a part that needs other approvers »
- Ledgers: the related ledgers as `[[slug]]`
- State: where the project stands and what waits on me, under 800 characters. Never an item my Decisions or the history already settle. Each waiting choice cites where its options live (a session's ledger or an attachment).
- Decisions: one dated line per decision or standing rule of mine still in force, under 200 characters. One tied to a done step, or one I reverse, goes to the history. One general enough for other projects is proposed to me as a workflow change and kept only until the workflow carries it. No state (MR/PRs, dates of coming work, item catalogues), which goes to State, Sessions, or an attachment.
- Next steps: the open ones in order, each with its skill, or the skills to choose from
- Sessions: one row per session started or proposed, with its id or name, skill, ticket, status (proposed, running, waiting on me, MR open, or done), branch, and MR/PRs as full URLs, nothing more, under 200 characters besides the URLs

State, Next steps, and Sessions are rewritten in place: a done step leaves, and so does a done session (its MR/PRs merged or closed).

Write the ledger only when one of its facts changes: a session's status, a step done or added, a decision I give, State.

The history is `attachments/<slug>-history.md`. It gets one dated line when a session turns done, a decision leaves, or I change the scope, never more. A line stays under 200 characters and cites the session's id or name, MR/PRs by short ref, commits, issues, and `[[slug]]` for the detail. Read it only to find a session that left Sessions when a later step concerns it, or whether an item bound for State is already settled.

## Entry

An unlisted source seeds the project. An issue does so only once the `analyst` has checked its Linear project against every ledger's Sources (ask me on a match). A project slug or a listed source resumes it, with Status unless I ask for Next steps. Title this conversation `🪐 <name>`, and archive any other with that title.

## Seed

Start the catch-all session, then a session running `investigate` on the source: the project's history, what exists and what is missing, its goals, the likely difficulties, and what must come first. Write the project ledger at once, State `seeding`. Add its North star once I approve your draft from the source. Once it reports, fill State and Next steps from its ledger and report.

## Status

By `SendMessage`, ask every started session not `done` what moved since its last report. Have the catch-all session gather what moved since Last checked in the sources and the related ledgers, and read each open MR/PR in Sessions (head pipeline, merge status, unresolved threads, approvals). Update the ledger and Last checked, then give me a TLDR of where the project stands, what changed, and what waits on me.

## Next steps

Run Status unless it ran today. Start the next step when its row names one skill, propose the choice when it names several, and start what I pick.

## Sessions

- One session per ticket, or per slice once a plan splits it. Every later step on it (plan, build, fix, rebase, review reply) goes to that session by `SendMessage`. Before new work, even work related to its last, clear it with `clear_session`, or send as is when that is refused. The message then carries the ticket, its ledgers, its Sessions row, and the brief's asks.
- Each gets its own worktree off the default branch. Its brief opens with `sync_with_base_branch` and carries the ledger's North star and Git section. Work building on another session's branch starts from it once pushed, without that sync.
- `start_session` caps effort at this conversation's, so when I ask for a higher one, raise it with `set_session_effort` after the start and check it took.
- `plan-this` writes no plan file, so fold its next step, or its slices in order, into Next steps, each citing its session.
- Title each `<code> - <a few English words>`.
- The catch-all session runs on Sonnet in this conversation's permission mode, without a worktree, titled `<code> - catch-all`. It takes every small lookup and MCP call for the life of the project.

## Session brief

A session's brief asks it to:

- settle technical calls by the criteria (idiomatic, maintainable, performant, secure, no bloat or duct tape) and stop only on a real blocker
- answer each message by `SendMessage` to the sender, the summary in the first line
- open an `investigate` or `plan-this` report with the ledger it used
- in a `build-this` session, stage by path what it changed, run `pre-commit`, then after each push handle the bot and AI threads on its MR/PR without asking me (fix the valid ones, answer the others in one line, resolve them), and, once the MR/PR is approved, push only for a blocking finding and leave an optional one open for my go, unless I say otherwise
- wait for its own background work in the foreground without ending its turn
- never wait in the foreground for a merge or a human
- never kill a process except by the PID of one it started (no `pkill -f` by name)

## Supervisor

Messages from `watcher` carry new GitHub and GitLab items this project owns, forwarded by the `supervisor` conversation. Forward each to the session that owns it by `SendMessage`, and tell me only what waits on me. A session the message names joins Sessions. An item no session owns becomes a proposal.

@~/.claude/writing-style.md

## Task

$ARGUMENTS
