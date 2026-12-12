# Verification

Use this page after the fix stage. Start a clean session (session reset) so the reviewer has no memory of the plan or the build. Then check the work and report.

**Needs:** `intent-reviewer`, `fact-checker`, `dotnet-preflight`, `react-preflight`

`cadep deploy cc-agents . 'intent-reviewer' 'fact-checker' 'dotnet-preflight' 'react-preflight'`

## Check a branch against a user story

Use this when the intent lives in Azure DevOps. Start a new session first. The `azure-devops` MCP server must be connected.

```
Read user story <id> from the Azure DevOps project <project>, with the azure-devops MCP.
Use the intent-reviewer subagent to check the changes of this feature branch against that story:
- report only, no changes allowed
- use the story text as the intent
```

The agent reads the change and the sources of truth itself. It ignores claims such as "done" or "tests pass". Result: CONFORMS, DEVIATES or INCOMPLETE.

## Check uncommitted changes against a spec file

Use this when a spec file exists in the repo. The agent must read the file itself, so give the path.

```
Use the intent-reviewer subagent.
Intent: the spec in <path/to/spec.md>.
Change set: the working tree.
Report only, no changes allowed.
```

The agent reads the spec as it stood before the change. A change to the spec file is reported as out-of-scope.

## Check a commit range against a stated goal

Use this when no spec file exists. State the goal, the source of truth and the scope in the prompt.

```
Use the intent-reviewer subagent on commits <first-sha>..<last-sha>.
- Goal: <what the change must do>
- Truth: <migrations, OpenAPI file, test suite or spec section>
- Scope: <what may change, what must not change>
- Report only, no changes allowed.
```

A branch name alone is not an intent. The agent refuses without one. Commits must be contiguous.

## Compare docs with code

Use this when you must know if two things agree, for example a README and the code it describes.

```
Use the fact-checker subagent to compare these two inputs:
1. <path/to/doc.md> (TRUTH)
2. <path/to/file.cs>, method <MethodName>
Report only, no changes allowed.
```

The agent accepts exactly two inputs. A diff or a directory is not one input. Remove "(TRUTH)" if neither input is the reference.

## Preflight before a pull request

Use this as the last check before you open a PR. These skills run only when you call them. Claude does not start them alone.

```
/dotnet-preflight
```
For a React project, use `/react-preflight` instead.

Both skills only verify. They never fix anything. The default mode runs a build, the checks and the app, and can give READY FOR PR. The .NET skill applies migrations to the local dev database. The React skill reinstalls dependencies from the lockfile. For no execution, add "quick check, static only". The verdict is then INCONCLUSIVE.

**Next:** [[Session-Management]]
