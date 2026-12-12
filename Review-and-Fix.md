# Review and Fix
Use this page after Build, to find problems and then fix them. These agents only report: `bug-hunter`, `design-reviewer`, `test-auditor`, `convention-auditor`, `rest-auditor`, `legacy-guard`, `dotnet-cs-expert`, `dotnet-warning-audit`. All other agents on this page edit files.

**Needs:** `complexity-pruner`, `bug-hunter`, `test-auditor`, `comment-sweeper`, `code-fixer`, `test-fixer`, `task-completer`, `code-refactorer`

## Find over-engineering
Use it after a build, to get a report before any change.

```
Use the complexity-pruner skill in review mode:
- identify "true refactoring opportunities" (not evolutive refactoring), bugs, issues in the codebase
- flag advice or low-priority warnings
- operate on tracked updated files; otherwise look at the last commit
- report only, no changes allowed
```
Without "review", the skill edits files and can hand refactorings to `code-refactorer`. In review mode it never delegates.

## Find over-engineering by project
Use it on a large solution, to get one report for each project.

```
Fan out complexity-pruner instances, one for each project:
- avoid Test and FE project
- identify "true refactoring opportunities" (not evolutive refactoring), bugs, issues in the project
- flag advice or low-priority warnings
- operate on tracked updated files; otherwise look at the last commit
- report only, no changes allowed
```
Each instance reports on its own project. Read all reports before you fix anything.

## Hunt bugs in a branch
Use it before a merge, to find defects in the changes only.

```
Use the bug-hunter agent on the diff of <branch> against <base-branch>:
- kinds: <security, data, concurrency> (leave out to search all kinds)
- report only, no changes allowed
```
It runs no tests and fixes nothing. Errors are proven by the code, warnings are inferred.
Other report-only checks: `design-reviewer` and `convention-auditor` (need an explicit scope), `rest-auditor`, `legacy-guard`, `dotnet-cs-expert`, and `/dotnet-warning-audit` (you type it).

## Audit the tests
Use it when tests pass but you doubt their value.

```
Use the test-auditor agent on the tests changed in <branch> against <base-branch>:
- find weak assertions, over-mocking, disabled tests, flaky tests, and name or body drift
- report only, no changes allowed
```
It never runs tests. To find behavior that no test covers, ask for gaps: "Use the test-auditor agent in gaps mode on <feature>".

## Clean up comments
Use it to remove comments that only repeat the code.

```
Use the comment-sweeper agent in editor mode on <path>:
- remove comments with no signal: restated code, commented-out code, generated residue
- rewrite comments that are too long, keep every fact
- report comments that contradict the code, do not edit them
```
It edits comments only, never code. Give paths, not a diff. For a preview, say "reviewer mode, report only".

## Fix the findings
Use it after a report, to fix each finding with a small, separate change.

```
Fan out code-fixer agents, one for each finding in the report above:
- one finding for each agent
- change only what the finding needs
- agents that touch the same file run one after the other
- build, or run the related test, after each fix
- stop and report if a fix needs a new feature or a redesign
```
If fixes break tests, use `test-fixer`. It only repairs failing tests and adds no test.
After two failed fixes of one finding, use the `task-completer` agent on it. Give it the error output and the failed attempts.

**Next:** [[Verification]]
