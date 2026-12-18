---
name: fix
description: Fix a bug properly - reproduce, find the root cause, write a failing test, make the smallest fix.
argument-hint: "<what is wrong, and your own guess if you have one>"
disable-model-invocation: true
---

# /fix - find the cause, then fix it

Bug: $ARGUMENTS

## 1. Reproduce
State expected and actual behaviour. Trigger the bug with a test, command or
request and show the real output. Put temporary repro files in the system temp
folder and delete them when done.
If you cannot reproduce it, say so and ask for what is missing. Do not guess at
a fix.

## 2. Find the root cause
Trace from the symptom back to the first place something goes wrong. If the
developer gave a guess, test it first and say whether the evidence supports it.
Consider at least one other cause and say what ruled it out.

## 3. Explain, then stop
- **Cause**: plain English, with `path:line`.
- **Evidence**: what proves it.
- **Fix**: the smallest change, and why it belongs there and not at the symptom.
- **Risk**: who else calls this code.

Wait for the developer's OK before editing the project.

## 4. Fix
1. Add a test that fails because of the bug. Run it and show it failing.
2. Make the fix. Run the test and show it passing.
3. Run the tests around it.
4. Search for the same mistake elsewhere. List what you find; do not fix it
   without asking.

Finish with what changed and why, in 2 to 4 sentences, then suggest `/check`.
