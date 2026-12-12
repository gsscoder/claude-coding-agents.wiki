# Coding Agents Wiki
Ready-to-paste prompts for the agents and skills of [claude-coding-agents](https://github.com/gsscoder/claude-coding-agents). Each prompt names the agents explicitly. Deploy the agents first: see the [README](https://github.com/gsscoder/claude-coding-agents#installation).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gsscoder/claude-coding-agents/main/docs/pipeline-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gsscoder/claude-coding-agents/main/docs/pipeline-light.png">
  <img alt="Agent lifecycle map in six stages: understand, plan, build, review, fix, verify. The main path: feature-planner fans out to task-builder, test-builder and change-executor, then complexity-pruner, code-fixer, a session reset, intent-reviewer and fact-checker" src="https://raw.githubusercontent.com/gsscoder/claude-coding-agents/main/docs/pipeline-light.png" width="100%">
</picture>

## Pages
| Stage | Page | Use it to |
|---|---|---|
| 01 Understand, 02 Plan | [[Planning]] | Read code, settle the design, split work into steps |
| 03 Build | [[Implementation]] | Write the change and its tests |
| 04 Review, 05 Fix | [[Review-and-Fix]] | Find problems, then resolve each one |
| 06 Verify | [[Verification]] | Check the result against the intent |
| All | [[Session-Management]] | Save state, reset the session, report changes |

## Main path
1. Plan with `feature-planner`. Approve the steps.
2. Fan out `task-builder`, `test-builder` and `change-executor`, one per step.
3. Review with `complexity-pruner`. Fix with `code-fixer`.
4. Reset the session.
5. Verify with `intent-reviewer` and `fact-checker`.

## Rules for every prompt
- Use only the agents you deployed. Each installed agent adds startup context.
- Name the agent in the prompt. Claude then skips the agent choice.
- Say "report only" when you do not want changes.
- Reset the session before verification. The reviewer must not know the plan.
