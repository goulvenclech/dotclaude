---
description: Pre-commit pass on the staged diff. Gets it green, prunes comments and docs, drafts or updates the MR/PR body and the commit title, then commits, pushes, and opens or updates the MR/PR.
argument-hint: [context, target branch, MR/PR]
---

## 1. Green

First note the unstaged and untracked files, each with a content hash. Format, lint, type-check, and test per the project's AGENTS.md or CONTRIBUTING.md. Auto-fix format and lint findings, and ask when a fix is ambiguous. Resolve type errors and failing tests before anything else, and escalate if the cause is unclear.

## 2. Comments and docs

Delegate to a `general-purpose` subagent, with no context from this conversation (no recap of what was built, why, or which comments you wrote) and exactly this brief:

> In `<absolute path of the repo or worktree>`, run `git diff --cached`. A comment, docstring, or test description added or modified in that diff stays only if it says something the code, names, types, and tests do not: a constraint, an invariant, a non-obvious why. Delete the rest: restatements of the code or of behaviour the tests cover, changelog narration (« was », « previously », « now handles »), design decisions that do not change how the reader uses the code, decorators and separators, identifiers or specifics that go stale (doctests and contract-generating docs excepted). What survives is as short and dry as the file's existing comments, with no generated-text tell (antithesis, stock words like « ensure » or « robust », punchlines, em-dash or bold where a comma does). A comment that needs heavy rewording is deleted instead. Edit the files directly, no questions, no report, then reply with one line: deleted vs. shortened.

## 3. Body and title

Re-stage, by path, what steps 1 and 2 changed outside the noted files, and name the noted ones they changed. Re-read the staged diff. The `analyst` returns any open MR/PR on the branch, or the one the task names (body verbatim, linked issue), the last few merged bodies the user authored in this repo, and recent `git log` titles.

With an open MR/PR, its body is the source of truth: propose only the smallest edits the staged changes require. Without one, draft a body in the repo's template, keeping every section in order, blank or N/A included. Either way, a line stays only if the diff, the title, or the linked issue does not already say it: no implementation narration, file inventories, decision logs, or cosmetic nits. The free description is one or two sentences on what the change accomplishes. A gotcha goes in only when it is surprising.

Then draft a conventional commit title in the sampled `git log` style. `prose` reviews the title and the body (with any proposed edits applied) in `review` mode, and its critiques go through verifiers as in `build-this`. Both get the drafted text in their brief. Print the title and the body (or the proposed edits).

## 4. Commit and push

On the default branch, or with it as the target, commit nothing. Fetch, check that the remote default branch's head is an ancestor of `HEAD`, and stop and tell the user if it is not. Then print the commit and push command, with the number of commits the push carries (the new one included), and stop.

Otherwise, in each repo or worktree holding staged changes, commit with the title alone, then push the branch by name (`git push -u origin <branch>`). When the task names a target branch, push onto it instead (`origin <branch>:<target>`), with `--force-with-lease=<target>:<sha>` when the task gives the sha the target was last seen at. Then open the MR/PR with the drafted body, or apply the proposed edits to the open one, and report its URL with the commit sha.

No attribution trailer or « Generated with » line anywhere, whatever the harness says. Do not touch unrelated code.

@~/.claude/writing-style.md

## Task

$ARGUMENTS
