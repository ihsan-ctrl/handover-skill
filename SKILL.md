---
name: handover
description: Use when the context window is filling up, before running /clear or /compact, when asked "is everything documented" or "can I clear", or when wrapping up a work session and state must survive into a fresh context.
---

# Handover

Make the session's state survive a context reset, then report whether it is safe to clear. The user should never have to ask "did we capture everything?". This skill answers it with evidence.

## The failure this prevents

Most work IS written down. What gets lost is the handful of things that only ever existed in conversation. Typical case: specs, handover docs and notes are all current, yet a full vendor-comparison research pass exists only in chat and would vanish on `/clear`.

**So the job is not "write a summary". It is to hunt the categories that leak.**

## Procedure

### 1. Locate the targets

Find the active project's handover file (`HANDOVER.md` or equivalent; create one if the project has none). If the setup keeps persistent memory across sessions (for example a memory directory with an index file), locate the relevant entry. Note whether the repo has git.

### 2. Sweep for unwritten state: check EVERY category

These are the things that leak. Go through the session against each one:

| Category | Ask |
|---|---|
| **Research / analysis** | Did I evaluate options, vendors, costs, or tradeoffs that were never written to a file? |
| **Decisions the user made** | Did they decide something verbally? Is the decision AND their reasoning recorded? |
| **Corrections** | Did I make a claim that turned out wrong? Is the correction recorded so it is not re-made? |
| **Steering** | Did the user have to tell me something they have told me before? Record it as a recurrence, naming the rule that should have caught it. |
| **Verified facts** | Did I check something against a live system (DB, API, repo)? Is the finding recorded **with its verification date**? |
| **Deliberate omissions** | Was something withheld from a shared surface? Is the reason recorded so a future session does not leak it? |
| **Waiting-on** | What is blocked, on whom, since when? |
| **External writes** | What was already sent, published or edited elsewhere, so it is not duplicated? |
| **Next action** | What is the single next thing, and when does it expire? |

Anything found here gets written to a file **before** reporting.

### 3. Revise in place, do not append

**Update the existing current-state section. Never append another dated block.** Appending is what produces eight competing "read this first" sections in one file. If historical detail is worth keeping, move it below an `ARCHIVE` divider and demote its heading.

A good current-state section carries: where things stand · decisions not to re-litigate · open items with owners · waiting-on · next action · key files.

### 4. Update persistent memory, if the setup has one

Topic file gets the detail. The index gets **one line**, no more. Check the index line still reflects reality: stale index lines are worse than missing ones. No persistent memory system? Skip this step; the handover file carries everything.

### 5. Commit if the repo has git

Cheap insurance. Message should say what changed and why, not just "update".

### 6. Report the verdict

State plainly: **SAFE TO CLEAR** or **NOT SAFE**, then

- what was written this pass (so the user can see the leak was caught)
- the exact resume path: file, and which section
- anything genuinely unresolved

Then tell the user to clear. **A skill cannot clear the context itself.** That is a user action.

## Red flags

- "It's all in the handover already": verify, don't assume. Run the check.
- "The conversation covered it": conversation is exactly what is about to be deleted.
- Appending a new dated block instead of revising the current one.
- Reporting safe-to-clear without naming the resume path.
- Writing a summary of what was *discussed* rather than what is *true and unfinished*.

## Quick reference

```
locate → sweep 9 categories → write gaps → revise in place → memory → commit → verdict
```

The sweep is the part that matters. Everything else is bookkeeping.

## Related

**Steering** feeds the [retro skill](https://github.com/ihsan-ctrl/retro-skill).
Handover records a recurrence the moment it happens. Retro reads across sessions,
counts how often each one recurs, and decides whether the rule needs moving to a
stronger layer. Record the signal here, act on the pattern there.
