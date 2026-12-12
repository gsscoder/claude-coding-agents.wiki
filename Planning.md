# Planning
Use this page to understand code and plan work before you change anything. All agents here report only. They do not edit files.

**Needs:** `code-analyst`, `forensics-analyst`, `feature-planner`, `solution-architect`, `strategy-planner`

`cadep deploy cc-agents . 'code-analyst' 'forensics-analyst' 'feature-planner' 'solution-architect' 'strategy-planner'`

## Understand a feature before you change it
Use this when you must know how a feature works in the codebase.

```
Use the code-analyst subagent to explain how <feature> works:
- trace the flow from <entry point> to <storage or output>
- check that the documentation matches the code
- report only, no changes allowed
```

The report has a summary, findings with file and line citations, and open gaps. It also gives a complexity view based on the project stage.

## Reverse-engineer inherited files
Use this when you get unknown legacy files and you must understand them.

```
Use the forensics-analyst subagent on these files only: <file 1>, <file 2>.
Explain the data flow, the key behaviors, and the odd parts.
Report only, no changes allowed.
```

It reads only the files you name. If it needs more files, it tells you which ones and why. Give it migrations to see how a schema changed.

## Plan a user story and wait for approval
Use this when you want a step plan before any code changes.

```
Use the feature-planner subagent.
Read user story <id> from DevOps project <project>.
Divide it into steps. For each step, name the files and the risks.
Wait for my word before you start the implementation.
```

`feature-planner` has no DevOps tool. Give it an MCP tool or the Azure DevOps CLI, or paste the story text in the prompt.
To run the plan, see [[Implementation]].

## Check the impact of a change
Use this when you want to know the scope of a change and you do not want steps.

```
Use the feature-planner subagent in impact assessment mode for <change>.
Tell me what it touches, where it can conflict, and how complex it is.
Do not give implementation steps.
```

The answer ends with a complexity level and open questions.

## Compare design options
Use this for a big technical decision with more than one answer.

```
Use the solution-architect subagent.
Problem: <problem>. Constraints: <scale, team size, budget, stack>.
Compare the options and recommend one. Name the runner-up and the signs that would change your choice.
```

It reads your codebase first, then searches the web for current data. It asks you questions only if the answer would change the ranking.

## Make a high-level roadmap
Use this for a project plan, a next phase, or a technical debt backlog.

```
Use the strategy-planner skill.
Make a roadmap for <project or goal>.
Put the technical debt in priority order.
Wait for my approval before you save or run anything.
```

Add "multi-step plan" to get numbered phases with exit criteria. For a single feature, the skill hands the work to `feature-planner`.

**Next:** [[Implementation]]
