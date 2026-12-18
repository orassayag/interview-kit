---
name: scratch
description: Start a new project from an empty folder - clarify, agree the smallest version, then build one working path with one test.
argument-hint: "<the task, pasted as given>"
disable-model-invocation: true
---

# /scratch - start from nothing

Task: $ARGUMENTS

If the folder already holds a project, stop and recommend `/map` instead.

## 1. Clarify
Restate the task in two sentences. Ask up to 5 questions, only ones whose answer
changes what gets built: inputs and outputs, scale, storage, what is out of
scope. Give a suggested default for each. Wait for the answers.

## 2. Agree the plan
Show, in under a page:
- **Smallest useful version**: what is in, and what is left out on purpose.
- **Two options** for stack or design, one tradeoff each, and your pick. Use the
  stack the task names. Otherwise default to TypeScript on Node or Python with
  pytest, whichever fits. Prefer in-memory or SQLite storage over a server.
- **Data shapes and interfaces**: main types, endpoints or function signatures.
- **Stages**: 2 to 5, most important first, each one runnable when finished.

Stop. Write no code until the developer approves.

## 3. Build the first path only
Check which tools are installed, then create the minimum project: one real path
working end to end, one passing test, one command to run and one to test. Add a
`.gitignore`. No auth, Docker, CI or config layers unless the task asks.

Run the app and the test, and show the output.

## 4. Stop
Report what works, the run and test commands, and the remaining stages. Suggest
`/feature <next stage>`.
