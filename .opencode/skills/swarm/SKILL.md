---
name: Swarm
description: Execute tasks with maximum subagent orchestration and parallelization.
---

# Swarm

If invoked without a task, ask what to swarm.

Maximize parallel execution. Token usage is not a constraint.

1. Split the task into every useful independent workstream. Impose no arbitrary
   agent limit and never serialize work that can run in parallel.
2. Launch all ready subagents together. Use `explore` for research and
   `general` for execution. Start new waves as dependencies clear.
3. Give each agent complete context, a concrete deliverable, and exclusive
   write ownership. The coordinator owns shared files and integration.
   Workers must not spawn more agents.
4. Handle non-overlapping work while agents run. Do not poll or duplicate
   delegated work.
5. Account for every agent, integrate the results, run relevant validation,
   and report outcomes and failures.

Normal permissions and safety rules still apply. If work is genuinely
indivisible, do it directly rather than inventing busywork.
