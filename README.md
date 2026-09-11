# Handover

A [Claude Code](https://claude.com/claude-code) skill that makes your session state survive `/clear`.

## The problem

Long Claude Code sessions accumulate state that lives only in the conversation: research you never wrote down, decisions made verbally, corrections to wrong claims, things you deliberately left out of shared docs. Run `/clear` and all of it is gone. A generic "summarize the session" prompt misses most of it, because the model summarizes what was *discussed* instead of hunting for what was *never written to a file*.

This skill turns the wrap-up into a checklist-driven audit. It sweeps 9 categories of state that leak, writes the gaps to files, updates your handover doc in place (no pile of stale dated blocks), commits, and then reports a plain verdict: **SAFE TO CLEAR** or **NOT SAFE**, with the exact file and section to resume from.

## Install

```bash
git clone https://github.com/ihsan-ctrl/handover-skill ~/.claude/skills/handover
```

That's it. The skill is available in every Claude Code session as `/handover`.

To install for a single project instead, clone into `.claude/skills/handover` inside the project.

## Usage

Type `/handover` when:

- your context window is filling up (around 60-70% is a good trigger point)
- you are about to run `/clear` or `/compact`
- you are wrapping up a work session and want to resume cleanly later

Claude will also trigger it on its own when you ask things like "is everything documented?" or "can I clear?".

## What it does

1. **Locates** the project's handover file and any persistent memory entry
2. **Sweeps** the session against 9 leak-prone categories: unwritten research, verbal decisions, corrections, repeated steering, verified facts, deliberate omissions, waiting-on items, external writes, and the next action
3. **Writes** anything it finds to files before reporting
4. **Revises** the handover doc's current-state section in place instead of appending yet another dated block
5. **Commits** if the repo has git
6. **Reports** SAFE TO CLEAR or NOT SAFE, plus the exact resume path

## Works with or without a memory setup

If you use a persistent memory system (like Claude Code's auto-memory), the skill keeps its index in sync. If you don't, it skips that step and the handover file carries everything.

## Related

[retro-skill](https://github.com/ihsan-ctrl/retro-skill) reads across many sessions to find which corrections keep recurring, and whether each one needs a new rule, a stronger rule, or a deleted one. Handover feeds it by recording repeated steering as it happens. The two are independent.

## License

MIT
