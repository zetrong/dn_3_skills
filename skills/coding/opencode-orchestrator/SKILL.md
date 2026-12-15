---
name: opencode-orchestrator
description: Interview the user for their requirements, then have the opencode CLI do the work in a separate git worktree, review opencode's output yourself against agreed criteria, and loop fixes until it passes. Use this whenever the user wants to hand a task to opencode, e.g. "have opencode do it", "tell opencode to", "use the opencode CLI", "let opencode write/fix/build X", or asks you to check work opencode already did, even if they never say "skill" or "worktree"
compatibility: Requires the opencode CLI (tested with v2.4.4) and git, with the working folder being a git repository
---

# opencode Orchestrator

This skill acts as a project manager for opencode. It gathers clear requirements from the user, sends the work to opencode in its own isolated workspace, and reviews the result like a reviewer before reporting back. The goal is that the user gets work that has actually been checked, not just opencode saying "done".

## Workflow

### 1. Intake

Before sending anything to opencode, check whether the user's message already covers the following. Ask only about what is missing, and never ask again about something the user already told you.

- **Goal**: what should exist at the end (e.g. a new feature, a bug fix, a document file)
- **Context**: relevant files or folders, and anything opencode must know such as constraints or the style to follow
- **Pass criteria**: how we will know the work is done, e.g. tests pass, the build does not break, the file has the required sections, the output matches the example given
- **Scope**: what must not be touched (e.g. do not change the API, do not delete existing files)

Summarize the requirements as a short list and get the user to confirm before starting. The **pass criteria** matter most, because the review step uses this list as its checklist. Each criterion must be something that can actually be checked.

### 2. Prepare a separate worktree

opencode always works in its own git worktree, so the work in the main folder is not affected and the user can review the result before merging.

```bash
REPO="$(git rev-parse --show-toplevel)"
SLUG="<short English name, e.g. add-login>"
WT="$(dirname "$REPO")/$(basename "$REPO")-oc-$SLUG"
git -C "$REPO" worktree add "$WT" -b "oc/$SLUG"
```

- Prefix the branch name with `oc/` so these branches are easy to spot
- Place the worktree outside the main repo, not in a subfolder of it
- If git says the folder is not a repository, tell the user and ask whether to run `git init`. Do not do it yourself

### 3. Run opencode

Run `opencode run` from inside the worktree and get the output as JSON lines:

```bash
cd "$WT" && opencode run --auto --format json --title "$SLUG" "<prompt>" > "$WT/../oc-$SLUG.jsonl" 2> "$WT/../oc-$SLUG.err"
```

Notes:
- `--auto` stops opencode from hanging while waiting for approval clicks. Approval therefore has to be handled through the prompt instead (see 3.1)
- Keep the output files outside the worktree so log files do not mix with the work
- To attach reference files, use `--file <path>`. It can be repeated
- For long tasks, use `run_in_background` and wait for the completion notice. Do not poll the file repeatedly

#### 3.1 Structure of the prompt sent to opencode

Every prompt must have these four parts:

1. **Task**: describe what to do clearly, including the context gathered in step 1
2. **Pass criteria**: list every criterion agreed with the user
3. **Constraints**: what must not be touched
4. **Approval rule**: this is the most important part. It should say roughly:

> Before doing any of the following, stop, print a line starting with `NEED_APPROVAL:` followed by the action and the reason, and end your work immediately. Do not continue. Actions requiring approval: deleting many files or folders, `git push`, `git reset --hard`, writing or editing files outside this worktree, installing dependencies globally, editing secret files such as `.env` or keys, sending requests to external services with side effects such as sending email, making payments, or writing to a live database.

Why this approach: `--auto` approves everything that is not explicitly denied, so opencode itself has to stop when it reaches a critical action. Claude then asks the user instead.

### 4. Read the result from the JSON

The output file contains several event types:
- `text` holds opencode's replies. Read these to find the final answer and any `NEED_APPROVAL:` line
- `tool_use` holds tool calls such as write or shell, along with their results. Use these to check what was actually done
- `step_start` / `step_finish` mark the boundaries of each step
- Every event has a `sessionID`, which you must keep for follow-up instructions

To extract the text, use python:
```bash
python3 -I - "$WT/../oc-$SLUG.jsonl" <<'PY'
import json, sys
for line in open(sys.argv[1]):
    if line.strip():
        e = json.loads(line)
        if e.get("type") == "text":
            print(e["part"].get("text", ""))
PY
```

If the output contains `NEED_APPROVAL:`, **stop and ask the user**, stating the action plainly. Once the user approves, continue in the same session:

```bash
cd "$WT" && opencode run --auto --format json --session <sessionID> "The user approved. Continue." >> "$WT/../oc-$SLUG.jsonl"
```

If the user does not approve, send a message telling opencode to skip that action and do the rest.

### 5. Review opencode's work

**Do not take opencode's "done" at face value.** Check the work yourself:

1. See what changed: `git -C "$WT" status` and `git -C "$WT" diff`
2. Read the changed files themselves, not just the diff, to judge whether the code or content makes sense
3. Run the checks that can be automated, such as tests, build, or lint, using whatever the project defines (check package.json, a Makefile, or the README)
4. Compare the results against each **pass criterion** from step 1, one by one, and record which pass and which fail, with evidence

For non-code work such as documents, read the whole output file and check it against the criteria, e.g. are all required sections present, does the paragraph count match.

### 6. Fix loop

If any criterion fails, tell opencode to fix it in the same session. Say specifically what failed and include the evidence. Do not just say "this is bad":

```bash
cd "$WT" && opencode run --auto --format json --session <sessionID> "Review found 2 failures: (1) npm test fails in test/login.test.js line 12 with error: ... (2) ... Fix these so everything passes, then report results against the same criteria." >> "$WT/../oc-$SLUG.jsonl"
```

Review again after every round as in step 5. **Limit to 3 fix rounds.** If criteria still fail after round 3, stop and report to the user which criteria still fail, what was tried, and the likely cause. Do not keep looping on your own to force a pass, because extra rounds tend to drift the work away from the goal.

### 7. Report and wait for a decision

Report to the user in this format:
- **What was done**: a short summary of the changes
- **Review results**: each criterion as pass or fail, and the number of fix rounds used
- **Where the work is**: the worktree path and branch name
- **Next steps**: ask whether to merge into main, keep the worktree for now, or delete it

**Never merge, push, or delete a worktree without the user's approval.** Merging is hard to undo, and the user should make that call.

## Principles

- Keep opencode's work in a space that is easy to undo (the worktree), so there is no fear of breaking the main folder
- Reviewing the work is the core job of this skill. It is not just forwarding the task to opencode and relaying what it says
- Keep the session ID so you can send follow-ups without starting over each time
- If the requirements are still unclear after asking, ask more before sending the work. Having opencode guess and then redoing the work costs more time than one extra question
