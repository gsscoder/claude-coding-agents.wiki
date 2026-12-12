# Session Management
Use this page to save work between sessions, report what a branch changed, and reset the session before verification.

**Needs:** `handoff`, `change-report`
Deploy: `cadep deploy cc-agents . 'handoff' 'change-report'`

Both skills are user-invocable only. Claude does not start them by itself. Type the slash command yourself.

## Save state before a long break
Use it when you stop in the middle of a task.
```
/handoff snap focus: finish the <feature> tests, then run the review
```
The skill writes one file in `.ai/sessions/` at the repo root. Git ignores it. The skill removes secrets.
The focus is optional. It tells the next session what to do first.

## Restore on another day
Use it in a new session on the same branch.
```
/handoff restore
```
The skill loads the newest untagged snapshot of the current branch. It reports commits and file changes since the snapshot. Then it waits for your instruction.
To load another branch, add its name: `/handoff restore <branch>`.

## Tag snapshots per task
Use it when you work on two lines of work on one branch.
```
/handoff snap:<tag> focus: <what the next session does>
/handoff restore:<tag>
```
A tag has 1 to 32 letters or digits. A tagged restore loads only snapshots with the same tag. A restore without a tag loads only untagged snapshots.
Run `/handoff clean` to delete snapshots older than 10 days. It keeps the newest one of each branch and tag pair, and at least 5 in total.

## Report what a branch changed
Use it before a review or a pull request.
```
/change-report current
```
The skill gives a table with one row per project, and test rows last. Counts come from a script. It does not change the repo.
`current` does not work on `main`, `master` or `develop`. Use no argument for working tree changes, or a commit hash for one commit.

## Reset before verification
Use it after the Fix stage and before `intent-reviewer` and `fact-checker`. A new session has no memory of your earlier choices, so the review stays independent.
```
/handoff snap focus: verify <feature> against <spec path>
/clear
```
`/clear` empties the context in the same window. You can also close Claude Code and start a new session.
Then run the prompts on [[Verification]]. Give each reviewer the spec path. Skip the snapshot if you do not need to continue later.

## Keep the installed set small
Use it when a project needs only a few agents. Claude Code loads the name and description of each installed agent at startup. More agents mean more context used.
```
cadep deploy cc-agents . 'task-builder' 'test-builder' 'code-fixer'
cadep set-asset agent . off '*'
cadep set-asset agent . on 'task-builder' 'test-*'
cadep set-asset skill . off 'dotnet-*' 'react-preflight'
```
Install at the project level. Run `cadep list .` to see the state. Run `/reload-plugins` or restart Claude Code after each change.

**Back:** [Home](Home)
