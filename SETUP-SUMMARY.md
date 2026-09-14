# ECC Setup Summary

This file is a short handoff for another agent (for example Claude) to help set up ECC correctly.

## What ECC Is

ECC is not only a memory tool.

It is an agent workflow layer that can improve:

- instructions and behavior through `AGENTS.md`, rules, and skills
- session continuity through local memory/session hooks
- repeated pattern learning through `continuous-learning-v2`
- quality and safety through review, testing, verification, and security workflows

## What ECC Can Do For Me

Direct benefits:

- make the agent follow stronger coding and workflow conventions
- load bounded prior context at session start
- save state before compaction / at session end
- observe repeated behavior and turn it into reusable "instincts"
- keep learned patterns project-scoped instead of mixing all projects together

Important limitation:

- Claude Code has the strongest hook/memory support
- Codex support is useful, but more instruction-based; it does not have full Claude-style hook parity

## User-Level vs Project-Level

ECC supports both.

### User-level targets

- `claude` -> installs under `~/.claude/`
- `codex` -> installs under `~/.codex/`
- `opencode` -> installs under `~/.opencode/`
- `qwen` -> installs under `~/.qwen/`

### Project-level targets

- `claude-project` -> installs under `<repo>/.claude/`
- `cursor` -> installs under `<repo>/.cursor/`
- `zed` -> installs under `<repo>/.zed/`
- `gemini` -> installs under `<repo>/.gemini/`
- `codebuddy` -> installs under `<repo>/.codebuddy/`
- `joycode` -> installs under `<repo>/.joycode/`
- `antigravity` -> installs under `<repo>/.agent/`

## How Memory Actually Works

There are two separate ideas:

### 1. Memory persistence hooks

These load/save bounded local context across sessions.

Examples mentioned by the repo:

- `session-start.js`
- `pre-compact.js`
- `session-end.js`
- `observe-runner.js`
- `session-activity-tracker.js`

These are mostly strongest in Claude Code / hook-capable harnesses.

### 2. Continuous learning v2

This observes repeated behavior and stores "instincts".

Important detail:

- storage is local to the machine
- behavior is project-scoped by default
- one project's patterns should not automatically contaminate another project's patterns

So memory is:

- local in storage
- project-scoped in organization/behavior

## Recommended Starting Approach

Start minimal.

Do **not** stack multiple install methods.

The repo explicitly warns against doing a plugin install and then also doing a full manual install on top of it.

### For Claude Code

Best if I want stronger memory/hook support:

- easiest path: `/plugin install ecc@ecc`
- then manually copy only the rules I want under `~/.claude/rules/ecc/`

Alternative manual path:

- `.\install.ps1 --profile minimal --target claude`

If I want a project-only Claude setup instead of user-wide:

- `.\install.ps1 --profile minimal --target claude-project`

If I want hooks later:

- add `hooks-runtime` instead of installing everything at once

### For Codex

Useful for:

- better instructions
- skills
- `AGENTS.md`-driven behavior
- config and workflow structure

Less suitable for:

- full automatic Claude-style hook memory

Codex target is primarily user-level:

- installs under `~/.codex/`

## Safe Defaults

If uncertain, choose one of these:

### Option A: global Claude setup

Use if I want ECC available across many projects:

```powershell
.\install.ps1 --profile minimal --target claude
```

### Option B: project-only Claude setup

Use if I want isolation to one repo:

```powershell
.\install.ps1 --profile minimal --target claude-project
```

### Option C: Codex guidance-focused setup

Use if I mainly want better agent behavior in Codex:

```powershell
.\install.ps1 --profile minimal --target codex
```

## Questions Claude Should Help Me Answer

1. Which harness am I actually using most?
   - Claude Code
   - Codex
   - Cursor
   - OpenCode

2. Do I want ECC available globally, or only inside this one project?

3. Do I want hook-based memory now, or should I start with minimal instructions/rules first?

4. Do I want project-scoped memory separation between projects?

5. Which language/framework rule packs should be installed first?
   - likely start with `rules/common`
   - then only the one or two language/framework packs I actually use

## What Claude Should Avoid

- Do not combine plugin install plus full manual install
- Do not install every rule pack unless explicitly needed
- Do not assume Codex has full Claude hook parity
- Do not start with the heaviest possible profile unless there is a specific reason

## Suggested Next Step

Ask Claude to do this:

> Read this `SETUP-SUMMARY.md` and recommend the smallest correct ECC setup for my actual harness and goal. I want a setup that is easy to maintain, avoids duplicate installs, and only enables memory features if they genuinely help my workflow.
