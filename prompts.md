# Chat-only version

For when you cannot add files. Paste the prompt you need, with the task below it.

## Rules (paste once, first)

```text
Working rules for this session: follow the repo's existing patterns. Make the smallest change that solves the task, with no unrelated refactoring. Ask before adding a dependency. Keep the code simple enough for me to explain out loud. Never edit a test just to make it pass. Ask when a requirement is unclear, and state any assumption. Never say something works unless you ran it. Do not commit or push. Keep answers short and point at code as path:line.
```

## scratch

```text
We are starting from an empty folder. Restate the task, then ask up to 5 questions that change what gets built, each with a suggested default. After my answers, show a plan under one page: smallest useful version, what is left out, two options with a tradeoff and your pick, main types or endpoints, and 2 to 5 runnable stages. Write no code until I approve. Then build only the first end-to-end path with one passing test, run both, and stop.
Task:
```

## map

```text
Read only, do not edit. Explain this project in one screen: what it is, exact run and test commands, the main flow as numbered steps with path:line, and the conventions to copy. Run the existing tests, type-check and lint, and name every failure so we know what was already broken. Say where my task lands, who else calls that code, and what you could not confirm.
Task:
```

## feature

```text
Find the closest thing this project already does and name it with path:line. Ask only the questions that change the result. Then show the behaviour including edge cases, the approach and one rejected alternative, the files to change, and 1 to 4 small stages. Write no code until I approve. Then build one stage with its test, run it, explain it in 2 to 4 plain sentences, and stop.
Feature:
```

## fix

```text
Reproduce this bug first and show the real output. Trace it to the root cause, test my guess if I gave one, and rule out at least one other cause. Explain the cause in plain English with path:line, the smallest fix, and who else calls that code. Then wait for my OK. After that: write a failing test and show it failing, make the fix, show it passing, run the nearby tests, and list any other places with the same mistake without fixing them.
Bug:
```

## check

```text
Report only, do not fix. Run the project's own type-check, lint, tests and build, continuing after failures. Then try the main flow and the changed behaviour for real, including one bad input, and stop anything you started. Show a table of check, command and result. Mark each failure as new, already there, or unknown compared with the failures you listed earlier. List anything you skipped.
```

## defend

```text
Read only. Review the full diff, or all the source in a new project, for bugs, broken callers, unrelated changes and missing tests. List real problems only, with path:line and an input that goes wrong. Then give me a 3-sentence opening, the order to show the code, each decision with its alternative and cost, the known limits, and the 5 to 8 most likely questions with honest short answers.
```
