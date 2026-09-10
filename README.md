# William Duyck Skills

[![skills.sh](https://skills.sh/b/fuzzyfox/skills)](https://skills.sh/fuzzyfox/skills)

Canonical skill catalog and maintenance workspace for the skills I author and the external skill sources I install from directly.

This repository is designed to work with the `skills` CLI so the catalog can be installed from a local path, GitHub repo, or repo URL.

## Goals

- Keep authored skills in one installable catalog.
- Track external skill sources and exact skill names with clear provenance.
- Document external providers that are part of my local skill set even when their skills are not copied into this repo.
- Preserve a clean separation between versioned catalog content and local agent install directories.

## Skills

### Handoff and Session Continuation

Use these skills when you want to package the current session for another agent or continue the work in a fresh session.

- **[handoff](./skills/handoff/SKILL.md)** - Compact the current conversation into a handoff document for another agent to pick up.

  Source: Matt Pocock, the only change is to make it model invokable.

  ```bash
  npx skills add fuzzyfox/skills --skill handoff
  ```

- **[spawn](./skills/spawn/SKILL.md)** - Create a handoff and open a new agent session in a fresh `tmux` window to continue the work. Unidirectional and fire-and-forget; reach for `dispatch` when you want the child to be able to report back.

  ```bash
  npx skills add fuzzyfox/skills --skill spawn
  ```

### Inter-Agent Mailbox

Use these skills when one agent session needs to hand work to another and receive replies, across any harness (Claude Code, Codex, OpenCode). `mailbox` is the ability (the filesystem fabric); `handback` and `dispatch` are thin procedures that wield it.

- **[mailbox](./skills/mailbox/SKILL.md)** - Pure-filesystem inter-agent mailbox: per-session inboxes, atomic delivery of `handoff` documents, a name registry, and a turn-open wait flow. Ships `scripts/mailbox.sh` (the engine) with zero-dependency tests.

  ```bash
  npx skills add fuzzyfox/skills --skill mailbox
  ```

- **[handback](./skills/handback/SKILL.md)** - Return your work to the parent that created you. The primary return workflow for a child created via `dispatch`.

  ```bash
  npx skills add fuzzyfox/skills --skill handback
  ```

- **[dispatch](./skills/dispatch/SKILL.md)** - Dispatch work to another agent through the mailbox: to a named peer ("dispatch to `<name>`"), or, when no name is given and the context calls for it, a new agent wired to reply to you. The mailbox front door for both bridging existing sessions and spinning up a returning child.
  
  ```bash
  npx skills add fuzzyfox/skills --skill dispatch
  ```

### Delivery

Use this skill when implementation is done and you want to produce a clean commit message that matches the repo's intent and changelog semantics.

- **[commit](./skills/commit/SKILL.md)** - Commit staged changes as a Gitmoji-prefixed Conventional Commit.

  ```bash
  npx skills add fuzzyfox/skills --skill commit
  ```

Use this skill when implementation is ready to publish and you want a GitHub PR that follows the repository template, gives reviewers the right context, and updates a linked Linear issue.

- **[open-pr](./skills/open-pr/SKILL.md)** - Open, publish, or raise a GitHub PR that follows the repository template, gives reviewers concise context, and moves a linked Linear issue to Code Review.

  ```bash
  npx skills add fuzzyfox/skills --skill open-pr
  ```

Use this skill when a PR is open and you want the review loop run for you — automated reviewer feedback triaged, actioned or answered, and pushed — until the PR is approved.

- **[babysit](./skills/babysit/SKILL.md)** - Babysit an open PR to approval: watch CI and the automated reviewers, decide per comment whether to action it via `tdd` or push back in a reply, push, and keep looping until the bots have nothing left to say. Ends at approved and hands back — merging stays the operator's call.

  ```bash
  npx skills add fuzzyfox/skills --skill babysit
  ```

### Code Review

Use this skill when you want a branch or PR reviewed along separate standards, spec, and architecture axes rather than one blurred pass.

- **[review](./skills/review/SKILL.md)** - Review changes since a fixed point along three independent axes (Standards, Spec, Architecture) using three parallel sub-agents that never share context. Standards carries a Fowler smell baseline; the Architecture axis asks whether the change goes with the grain — keeping the system coherent and cheaper to change — tiers its findings, and routes the single strongest deepening opportunity to a concrete `/improve-codebase-architecture` follow-up. Ends on an explicit approval bar.

  Source: structure and the Standards/Spec axes adapted from Matt Pocock's [`code-review`](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) (dual-axis design plus the Fowler smell baseline); the Architecture axis draws its depth vocabulary (module, interface, depth, seam, deletion test) and the escalation follow-up from Matt Pocock / AI Hero's `codebase-design` and [`improve-codebase-architecture`](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md), and folds in "code judo", the file-size ceiling, and the approval bar from the Cursor team's [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/blob/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md).

  ```bash
  npx skills add fuzzyfox/skills --skill review
  ```

### Authoring and Output

Use this skill when producing markdown reports, changelogs, or dashboards that need embedded charts.

- **[quickchart](./skills/quickchart/SKILL.md)** - Generate chart images for markdown documents using the QuickChart API, with per-type recipes and a transport-aware build script.

  ```bash
  npx skills add fuzzyfox/skills --skill quickchart
  ```

- **[changelog](./skills/changelog/SKILL.md)** - Generate a markdown changelog for the changes between a fixed point and `HEAD`, enriched with issue-tracker context.

  Source: fixed-point mechanic adapted from Matt Pocock's in-progress [`review`](https://github.com/mattpocock/skills/blob/main/skills/in-progress/review/SKILL.md).

  ```bash
  npx skills add fuzzyfox/skills --skill changelog
  ```

### Outward Communication

Use this skill whenever an agent posts into a thread a human will read — so the message says an agent wrote it, and says it plainly.

- **[agent-voice](./skills/agent-voice/SKILL.md)** - Mark agent-written messages as agent-written and keep them plain: a leading disclosure callout naming both the model writing and the operator it posts on behalf of, and prose that opens on the decision instead of the pleasantries. Scoped to conversation — review comments, replies, Slack — and stays out of commits and tickets, which have their own conventions.

  ```bash
  npx skills add fuzzyfox/skills --skill agent-voice
  ```

### Communication Modes

Use this skill when you want responses stripped to the bone and an alarm raised on bloated prompts.

- **[desert-mode](./skills/desert-mode/SKILL.md)** - Ruthless token-minimization mode with a "token police" prompt-length check and an oasis exception for safety-critical replies.

  Source: adapted from Rob Conery, ["The Token Police"](https://bigmachine.io/articles/ai/the-token-police); escape route inspired by Matt Pocock's `caveman`.

  ```bash
  npx skills add fuzzyfox/skills --skill desert-mode
  ```

### Session Awareness

Use this skill when a large or long-running body of work needs to fit inside the subscription's usage windows.

- **[session-usage](./skills/session-usage/SKILL.md)** - Read remaining subscription headroom — percent consumed and time-to-reset for the 5-hour and weekly windows — so a fan-out or long autonomous run can be sized against it, and measure burn rate across a chunk rather than guessing it up front.

  Source: the `/api/oauth/usage` mechanism was found by reading [ccstatusline](https://github.com/sirmalloc/ccstatusline); no code copied.

  ```bash
  npx skills add fuzzyfox/skills --skill session-usage
  ```

## Install All Skills

Install everything from this repository:

```bash
npx skills add fuzzyfox/skills --all
```

List available skills without installing:

```bash
npx skills add fuzzyfox/skills --list
```

Use `--copy` if you want copied files instead of symlinks.


## Licensing

Authored content in this repository is MIT licensed.

Third-party skills referenced by this repository keep their upstream licenses.
