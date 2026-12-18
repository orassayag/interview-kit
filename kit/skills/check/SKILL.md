---
name: check
description: Quick check of the whole project - types, lint, tests, build and a smoke run - separating new failures from old ones. Reports only.
disable-model-invocation: true
---

# /check - does it really work

Report only. Do not fix, stage or commit anything.

## 1. Run the project's own commands
Find them in the manifest, Makefile, CI config or README. Run in this order and
keep going after a failure: type-check, lint, tests, build. No watch modes, and
put a time limit on anything that could hang. A check the project does not have
is `N/A`.

## 2. Smoke run
Use the main flow, and the changed behaviour, for real:
- **API**: start it, do one write and read it back, send one bad request.
- **CLI**: one normal run and one with bad input.
- **UI**: the build passes and the page is served. Say that nobody clicked it.
- **Library**: call the changed function from a short script.

Stop every process you started, even after a failure.

## 3. Compare with the baseline
Use the failures `/map` recorded in this conversation. Mark each failure **new**
or **already there**. With no baseline, mark it **unknown** and say whether it
touches changed code. Never call a failure old without evidence.

## 4. Report
One table: check, command, result. For each failure, the command to reproduce it
and the lines of output that matter. List anything skipped and why.

Last line: `Ready` or `N new failure(s)`, then suggest `/defend` or `/fix`.
