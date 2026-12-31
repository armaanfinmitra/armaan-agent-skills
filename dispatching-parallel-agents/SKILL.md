---
name: dispatching-parallel-agents
description: "Use when there are two or more independent tasks with no shared state — split them across sub-agents and run them at once. Fires when several unrelated things are broken, when research has separate questions, when a task splits into parallel lookups. Ported (MIT) from obra/superpowers, adapted for this agent's delegate_task."
license: MIT
metadata:
  source: "https://github.com/obra/superpowers"
---

# Dispatching parallel agents

## When to use

- Several failures with different root causes (different files, different subsystems).
- Research where each question stands alone (different companies, different laws, different sites).
- Anything where the second task does not need the first task's answer.

**Don't use when** the tasks are related (fixing one may fix the others), or they touch the same file or the same account.

## The pattern

1. **Split by domain.** Group the work so each piece can be understood on its own.
   - Bad: "fix the three failing tests" → one agent.
   - Good: one agent per failing test file, each independent.
2. **Write a self-contained brief for each.** The sub-agent has no memory of this conversation. Give it: the exact file or URL, the goal, the constraint ("don't touch anything else"), and the exact thing to return.
3. **Dispatch in one response.** Two or more `delegate_task` calls in the same message run in parallel. One per message is sequential.
4. **Set `background=false`** only when you need the result in this turn to continue; otherwise let them run in the background and carry on with other work.
5. **Check what came back.** A sub-agent's summary is a self-report. Open its file / diff before you rely on it.

## Brief template

```
Goal: <one sentence, what done looks like>
Context: <only the facts it needs; it cannot see this chat>
Scope: <files / URLs / accounts it may touch>
Do not: <what to leave alone>
Return: <fields, format, length> — write "not stated" instead of guessing
```

## Common mistakes

- Too broad ("look into the site") → the agent wanders. Name the page, the file, the question.
- No context → it guesses or asks questions it can't get answered.
- Two agents on the same file → they overwrite each other. Split by file.
- Trusting the summary → read the actual output.

## In this agent

- `delegate_task` for sub-agents; `run_program` with `asyncio.gather` for parallel connected-service calls.
- Sub-agents share the sandbox copy of files — give each its own files to write.
