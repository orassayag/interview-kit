---
name: defend
description: Final review before presenting - find bugs and unrelated changes in the diff, then prepare honest answers to likely questions.
disable-model-invocation: true
---

# /defend - review it, then explain it

Read only. Do not change code.

## 1. Review the change
Read the full diff, including untracked files. In a new project, read all the
source. Look for:
- **Bugs**: empty, null, duplicate, very large or invalid input; errors that are
  swallowed; async and ordering mistakes.
- **Broken callers**: everything that uses a changed function, type or endpoint.
- **Scope**: changes the task did not need, debug output, leftover files, secrets.
- **Tests**: behaviour that changed with no test that would catch it breaking.

List real problems only, worst first, each with `path:line` and an input that
goes wrong. If there are none, say so. Do not pad.

## 2. Prepare the walkthrough
- **Opening**: 3 sentences on the problem, the approach and the result.
- **Order to show the code**: files in the order the flow runs, one line each.
- **Decisions**: each with the reason, the alternative and the cost accepted.
- **Known limits**: what was left out, and what you would do next.

## 3. Likely questions
Give the 5 to 8 most likely, with short answers based on the code. Include "what
if there were 100 times more data", "what if this call fails" and "why not
<the obvious alternative>". If the code has no good answer, say that plainly
instead of inventing one.

End by asking whether to go through the problems with `/fix`.
