---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
---

# Requesting Code Review

Dispatch four code reviewer subagents, one per angle, to catch issues before they cascade. Each reviewer gets precisely crafted context for evaluation — never your session's history.

**Core principle:** Review early, review often.

## When to Request Review

**Mandatory:**
- After each task in subagent-driven development
- After completing major feature
- Before merge to main

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing complex bug

## How to Request

**1. Get git SHAs:**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or: git merge-base origin/main HEAD
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch four reviewer subagents, in parallel:**

Dispatch four `general-purpose` subagents in one message, each filling the
template at [code-reviewer.md](code-reviewer.md) with the same values and a
different `[ANGLE]`: the four texts under that file's `## Angles` (Correct;
Security and performance; No hidden traps; Project rules and lean).

**Placeholders:**
- `[DESCRIPTION]` - Brief summary of what you built
- `[PLAN_OR_REQUIREMENTS]` - What it should do
- `[BASE_SHA]` - Starting commit
- `[HEAD_SHA]` - Ending commit
- `[ANGLE]` - One angle's text from code-reviewer.md `## Angles`

**Without a subagent tool:** read code-reviewer.md and review the four
angles yourself, one pass per angle in the order listed, then write one
report as described in Merging the four reports.

**3. Merge the four reports** (see below).

**4. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Look at each Worth a look item: confirm it (it becomes a finding) or drop it
- Push back if reviewer is wrong (with reasoning)

## Merging the four reports

- Drop duplicates: same location and same cause. Keep the higher severity
  and the clearer write-up.
- Number findings continuously across all groups (Critical, Important,
  Minor, Worth a look), so your human partner can say "fix 2 and 5".
- One `What this change does:`, one `Declined to judge:` list (the union),
  one `Verdict:`. `Lean:` lines add up. `Not checked:` is the union.
- Drop "Nothing in my angle." lines; instead end with one line
  `Checked: correct, security and performance, hidden traps, rules and lean`.

## Example

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | cut -d' ' -f1)
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch four reviewer subagents in one message, same values, one ANGLE each]
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types
  PLAN_OR_REQUIREMENTS: Task 2 from docs/superpowers/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  ANGLE: 1. Correct | 2. Security and performance | 3. No hidden traps | 4. Project rules and lean

[Reviewers return; you merge]:
  What this change does: ...
  Important
  1. **Missing progress indicators** (`indexer.ts:L130`)
     - What this is: ... Problem: ... Fix: ... If we skip it: ...
  Worth a look
  2. **Repair assumes the index file is UTF-8** (`indexer.ts:L88`)
     - ... To confirm: check what writes the index on Windows.
  Verdict: fix 1 first.
  Checked: correct, security and performance, hidden traps, rules and lean

You: [Fix progress indicators, check item 2]
[Continue to Task 3]
```

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "One reviewer is enough for this diff" | An angle with nothing to find costs one short report. A single pass reliably misses weak tests and unwritten assumptions. |
| "I'll just review the diff myself instead of dispatching a reviewer" | You're the coordinator — reviewing the diff inline burns the context window you need to keep driving the work. Dispatch a reviewer subagent: the diff and the evaluation live in its context, and only the findings come back to you. |
| "The reviewer needs my whole session history to understand the change" | Hand it precisely crafted context, never your session's history. That keeps the reviewer on the work product, not your thought process. |

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If reviewer wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification

See template at: [code-reviewer.md](code-reviewer.md)
