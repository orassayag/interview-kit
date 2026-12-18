---
name: feature
description: Add a feature in small stages - find the closest existing pattern, agree a short plan, then build one stage at a time.
argument-hint: "<the feature, or 'next'>"
disable-model-invocation: true
---

# /feature - add something, one stage at a time

Request: $ARGUMENTS

If a plan was already approved in this conversation and the request is empty,
"next" or one of its stages, go straight to step 3.

## 1. Find the pattern
Find the closest thing the project already does and read it fully, with its
tests. Name it with `path:line`. Reuse existing helpers before writing new ones.

## 2. Agree the plan
Ask only the questions that change the result, each with a suggested default.
Then show:
- **Behaviour**: what it does, including empty, invalid and duplicate input.
- **Approach**: the pattern being copied, and one alternative with why it lost.
- **Files**: each file to change, and why.
- **Stages**: 1 to 4, each small enough to explain and test alone.

Stop. Write no code until the developer approves.

## 3. Build one stage
Write the code and its test together, matching the project's style. Run the new
test and the tests around it. Fix what this stage broke.

## 4. Stop and hand over
- **Changed**: files with `path:line`.
- **How it works**: 2 to 4 plain sentences the developer can say out loud.
- **Proof**: the command and its result.
- **Next**: the next stage, or `/check` if this was the last.

Never start the next stage on your own.
