# Implementation
Use this page to build the code after planning (stage 03 Build).

**Needs:** `feature-builder`, `task-builder`, `test-builder`, `change-executor`, `test-fixer`, `code-fixer`, `frontend-builder`, `ui-finisher`, `code-refactorer`, `bicep-expert`
Deploy example: `cadep deploy cc-agents . 'task-builder' 'test-builder' 'change-executor'`

## Run the plan
Use this recipe when `feature-planner` gave you a list of steps.
```
Fan out the fittest subagent to complete every step of the plan.
Wait for my word if a step has an open design decision.
```
Each agent declines work that is not in its scope. Read the decline notes. Then go to [[Review-and-Fix]].

## Run the plan with named agents
Use this recipe when you want to choose the agent for each kind of step.
```
Fan out the fittest subagent to complete every step:
- for ordinary code: task-builder, change-executor, test-builder (and frontend-builder for UI steps)
- for test code: test-builder and test-fixer
- for general corrections and issues: code-fixer
```
`task-builder` needs a settled design. `test-fixer` only repairs tests that exist. It does not add new tests.

## Build a feature or a REST endpoint
Use this recipe when you need code and tests, and you want one agent to own both.
```
Use feature-builder to implement <feature or endpoint> as described in <spec, story or plan>.
- follow the test convention of similar code in this repo
- if you need a design decision, ask me
```
`feature-builder` edits no file. It delegates to `task-builder` and `test-builder`, so install both. A REST endpoint gets unit tests and an HTTP-level integration test.

## Make one small change
Use this recipe for one atomic change, for example a rename or a config value.
```
Use change-executor to rename <OldName> to <NewName> in <path>, with all references.
Change nothing else.
```
`change-executor` declines work with more than one concern. It adds no tests or comments.

## Build a frontend, then polish it
Use this recipe for a new or changed UI.
```
Use frontend-builder to <build or change> <component or page> in <path>.
- mode: <match or design>
- <constraints, for example framework, copy, responsive>
```
```
Use ui-finisher on <path>. Improve spacing, contrast and interaction states.
Change no behavior, text or markup structure.
```
In `match` mode, `frontend-builder` copies the existing style. In `design` mode, it chooses the style. To get a report only, tell `ui-finisher` "report only, no changes allowed".

## Write or review Bicep
Use this recipe for Azure Bicep templates and parameter files.
```
Use bicep-expert to add <resource> to <path>.bicep.
- put environment values in the .bicepparam file
- do not deploy
```
```
Use bicep-expert to review <path>. Report only, no changes allowed.
```
`bicep-expert` validates with the Bicep CLI. It never deploys.

**Next:** [[Review-and-Fix]]
