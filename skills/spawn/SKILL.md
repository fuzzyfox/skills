---
name: spawn
description: Spawn a fresh agent session from the current one — hand the conversation off into a new tmux window that continues the work one-way, with no channel back.
disable-model-invocation: true
argument-hint: What will the next session be used for?
license: MIT
metadata:
  author: William Duyck
  version: "0.3"
---
## 1. Write the brief

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace.

Start the document with the date and time you wrote it, and tell the next agent that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

## 2. Open the window

Launch the same agent CLI that invoked this skill in a new tmux window with a 2-3 word name and a short prompt pointing at the brief:

```bash
PROMPT="Read the handoff brief at $BRIEF_PATH and continue from it."

# claude or codex: positional prompt
tmux new-window -n "$NAME" claude "$PROMPT"

# opencode: --prompt
tmux new-window -n "$NAME" opencode --prompt "$PROMPT"
```

Confirm the window opened (`tmux list-windows`) and report its name and the brief's path to the operator, so a failed launch can be retried from the same brief.

If tmux is unavailable, print the brief's path and the agent command so the operator can start the session manually.
