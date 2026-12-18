# Interview Kit

Six small [Claude Code](https://claude.com/claude-code) skills for a live coding
interview in an environment that is not your own. They are plain Markdown, work
with any language, and depend on nothing else.

They are built to keep **you** in charge: each one that writes code stops for your
approval first, builds in small pieces, and explains the result so you can too.

> **Ask first.** Check that the interviewer or recruiter is happy for you to bring
> your own prompts. If not, leave the kit out and practise the same flows by hand.

## Which flow do I use?

| You are asked to... | Flow |
|---|---|
| Build something **from scratch** | `/scratch` → `/feature` → `/check` → `/defend` |
| Add a **feature** to an existing project | `/map` → `/feature` → `/check` → `/defend` |
| Fix a **bug** in an existing project | `/map` → `/fix` → `/check` → `/defend` |

**Not sure?** Empty folder: `/scratch`. Anything else: `/map`, which ends by
recommending `/fix` or `/feature`.

Stay in one Claude session for the whole flow. `/check` uses the list of
already-failing tests that `/map` made earlier in the conversation.

## When to use each skill

| Skill | Use it when | What it does | Stops for you |
|---|---|---|---|
| `/scratch <task>` | The folder is empty | Asks questions, agrees the smallest version, then builds one working path with one test | After the questions, and before any code |
| `/map [task]` | You have just opened an existing project | Read-only tour: how to run it, main flow, conventions, what already fails, where your task lands | Makes no changes |
| `/feature <what>` | Something is missing | Finds the closest existing pattern, agrees a short plan, builds one stage with its test | Before any code, and after every stage |
| `/fix <what is wrong>` | Something behaves wrongly | Reproduces it, finds the root cause, writes a failing test, makes the smallest fix | Before editing |
| `/check` | You think you are done, or after a big stage | Types, lint, tests, build and a real run, separating new failures from old ones | Reports only |
| `/defend` | Just before you present | Reviews the diff, then prepares your walkthrough and likely questions | Makes no changes |

## The flows, step by step

### From scratch

1. `/scratch Build a URL shortener API`. Answer the questions, or say "defaults".
2. Read the plan, change what you disagree with, then approve it.
3. It builds the first working path. Run it yourself.
4. `/feature next` for each remaining stage. Explain each one before moving on.
5. `/check`, then `/defend`.

If time runs short, stop after any stage: each one leaves something that runs.

### New feature in an existing project

1. `/map Add CSV export to the orders page`. Read the main flow and open the files
   it points to.
2. `/feature Add CSV export to the orders page`. Approve or correct the plan.
3. `/feature next` until the stages are done.
4. `/check`, then `/defend`.

### Bug in an existing project

1. `/map Order totals are sometimes too low`.
2. **Say your own guess at the cause out loud.**
3. `/fix Order totals are too low, I suspect the discount`. It tests your guess
   instead of simply agreeing with it.
4. Check that you understand the cause, then approve the fix.
5. `/check`, then `/defend`.

## Install

Pick the first one your environment allows, then **restart `claude`** and type `/`
to confirm the skills are listed.

**1. Paste one file.** No network needed. Create a file called `kit.sh` in the
editor, paste in the contents of [`kit.sh`](kit.sh), and run:

```bash
bash kit.sh
```

Delete `kit.sh` afterwards if you created it inside the project.

**2. Clone.** No login needed.

```bash
git clone https://github.com/orassayag/interview-kit.git ~/interview-kit
bash ~/interview-kit/kit.sh
```

**3. No files at all.** Paste the prompts from [`prompts.md`](prompts.md) into the
chat.

### Options

| Command | Effect |
|---|---|
| `bash kit.sh` | Installs into `~/.claude`, so the project stays untouched |
| `bash kit.sh --project` | Installs into the project's `.claude` and hides it from `git status`. Use it when your home folder is not writable |
| `--force` | Replaces files that differ. By default they are skipped |
| `--uninstall` | Removes the kit and keeps anything you changed. Add `--project` if you installed that way |

It also installs `rules/interview-kit.md`, a short list of working rules such as
"smallest change" and "no new dependencies without asking". It never touches an
existing `CLAUDE.md`.

## Before the interview

- [ ] Ask whether you may bring your own prompts, and whether pasting and network
      access work.
- [ ] Do one from-scratch mock and one bug-fix mock. Together they use every skill.
- [ ] Practise once without the kit, in case you cannot install it.
- [ ] Do not sign in to personal accounts or copy your own `~/.claude` there.

## During the interview

- Talk while Claude works: say what you expect before you read the answer.
- Read every diff before you accept it. You will be asked about it.
- Disagree when you have a reason. Correcting a plan shows more than approving it.

## Changing the kit

Edit the files under [`kit/`](kit/), then regenerate the installer:

```bash
./build.sh
```
