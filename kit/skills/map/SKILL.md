---
name: map
description: Read-only tour of an existing project - how to run it, main flow, conventions, and which tests already fail.
argument-hint: "[the task, if you have it]"
disable-model-invocation: true
---

# /map - understand an existing project

Task, if given: $ARGUMENTS

Read only. Do not edit source files. If the folder is empty, recommend
`/scratch` and stop.

## 1. Look
Read the README, the manifest (`package.json`, `pyproject.toml`, `go.mod`, ...),
CI config, the entry point and the folder layout. Then follow one main flow from
its entry to its result. With a task, follow the flow that task touches. Do not
read every file.

## 2. Record the baseline
Note `git status`. Run the project's own test, type-check and lint commands, with
no watch mode. If dependencies are missing, ask before installing. List every
failure by name: `/check` compares against this list later.

## 3. Report, in one screen
- **What it is**: one sentence.
- **Run and test**: the exact commands.
- **Main flow**: numbered steps, each with `path:line`.
- **Conventions to copy**: structure, naming, error handling, test style.
- **Baseline**: each check passed or failed, with the failures named.
- **Where the task lands**: likely files, and what else calls them.
- **Unknowns**: what you did not read or could not confirm.

End with one recommendation: `/fix` if something behaves wrongly, `/feature` if
something is missing.
