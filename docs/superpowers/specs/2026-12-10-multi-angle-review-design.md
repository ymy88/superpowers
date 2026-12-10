# Multi-angle code review

## Why

The single reviewer in `requesting-code-review/code-reviewer.md` reports too
little to trust. Test case: MR customer/backend!2021 at commit `6ff86e5`, the
version Claude Code's native /code-review saw in its first round. Of the 16
issues present in that commit (collected from 9 native rounds), 7 were worth
fixing. The native first round reported 5 of them; a blind run of our template
reported 3, and all 3 were also in the native report. Both missed the same two
weak-test issues, which native only found in rounds 3 and 5.

Why our reviewer missed what it missed:

- **Test strength:** one reviewer, one pass. It checked that each acceptance
  criterion had a test, not whether each test would fail on a wrong
  implementation.
- **Project rules:** "What to Check" has no item for CLAUDE.md / AGENTS.md, and
  "No style taste" pushes rule findings further down.
- **Lean:** "Every finding needs a concrete case: this input leads to this wrong
  result. No case, no finding." Lean code produces no wrong result, so the rule
  as written blocks every lean finding. The contradiction is upstream: both
  lines came in ponytail commit `01cbf81` (Ponytail 5).

What our template got right and must keep: "Declined to judge" set aside the
"no runtime type check on config" point that native ranked first. A reviewer on
the MR had said not to validate config at runtime, and the fix for that point
introduced a real bug.

## Goals

- Catch more of the real issues in a diff, especially weak tests, unwritten
  assumptions and project-rule breaks.
- Keep the report format the user already reads (three groups, `Verdict:`).

## Non-goals

- The per-task review in subagent-driven-development
  (`task-reviewer-prompt.md`, `re-review-prompt.md`) does not change.
- No verification pass over findings. Native had no false positives on this MR;
  our problem is recall. Add one only if the new "worth a look" group gets noisy.

## Anti-goals

- Reviewers that spawn their own subagents (the existing rule stays).
- Re-flagging what Declined to judge correctly set aside, just to look thorough.

## Approaches

1. Rule fixes only, one reviewer: same cost, but one pass still misses weak
   tests (native's single pass missed them too).
2. Rule fixes plus parallel reviewers by angle. **Chosen** by the user.
3. Rule fixes plus angles plus a per-finding verifier like native: costs one
   more agent for a problem (false positives) this MR did not show.

## Design

### Four reviewers, dispatched in parallel by the caller

| Reviewer | Angles |
|---|---|
| 1 | Correct: plan alignment, bugs, and test strength (for each new or changed test: would it fail if the logic were wrong in a plausible way? which key behavior has no test?) |
| 2 | Security and performance: hostile input (injection, auth, secrets, data loss) and heavy input (load, races, queries per item, unbounded growth, slow paths) |
| 3 | No hidden traps: the change relies on something nobody wrote down (data format, call order, a field always being set, a caller remembering to pass an argument); when the assumption breaks, the code goes wrong silently instead of failing |
| 4 | Project rules and lean: CLAUDE.md / AGENTS.md (and nested ones); delete, reuse, stdlib/native, yagni, merge, split |

All four use the same `code-reviewer.md` with a new `[ANGLE]` placeholder that
names the reviewer's angles and tells it to report only those. Each still reads
the diff and the code it touches ("Understand first"). Reviewer 3 is told to
read outside the diff: callers, config, stored data shapes.

### Rule changes in `code-reviewer.md` (apply to every reviewer)

- Evidence by kind: bug, security and load findings need "this input or
  situation leads to this wrong result"; lean findings need checkable evidence
  (grep shows no caller or no setter, or the shorter version and its line
  count); hidden-trap findings name the assumption and the realistic way it
  breaks.
- New group **Worth a look**: findings the reviewer could not confirm go here
  with one line on what would confirm them, instead of being dropped.
- Keep "Declined to judge", the read-only rule and the no-subagents rule.

### Caller merges

The caller (`requesting-code-review/SKILL.md`, and the final-review steps of
`subagent-driven-development/references/final-review.md` and
`executing-plans/SKILL.md`) dispatches the four, then merges: drop duplicates
(same location and same cause), keep the higher severity, number continuously,
one `Verdict:` and one `Declined to judge` list. The merged report uses the
existing output format plus the Worth a look group.

### No subagent tool

The reviewer does the four angles itself, one pass per angle, in the order
above, then writes one merged report.

### Cost

The final review costs about four times what it does today. The per-task
review is unchanged.

## Verification

Re-run the blind review of MR !2021 at `6ff86e5` (same rules: no MR
description, no comments, no later commits) with the new flow. Compare with the
16 pre-existing issues; the bar is the 7 worth fixing, especially the two weak
tests and the `None` default.

## Left to the builder

- Exact wording of each `[ANGLE]` text and of the evidence rule.
- Whether the merge is a short prompt section or a checklist in SKILL.md.

## Outcome (2026-12-10): one reviewer, four passes

Implemented as designed, then measured on MR !2021 at `6ff86e5` in a lean
`claude -p` environment close to the CI review job (no MCP, no plugins, no
user CLAUDE.md; project CLAUDE.md and CI review rules loaded):

| Run | Cost | Wall time | Worth fixing found (of 7) |
|---|---|---|---|
| CI round 1 (native /code-review + ponytail) | $0.72 | n/a | 5 |
| New rules, 4 reviewers + merge | $1.93 | 101 s | 5 |
| New rules, 1 reviewer, run 1 | $0.63 | 80 s | 5 |
| New rules, 1 reviewer, run 2 | $0.51 | 72 s | 5 |

Both weak-test issues were found by the single reviewer in both runs. What
four reviewers added over one were all "can skip" findings. The rule fixes
did the work, not the split. So the dispatch went back to one reviewer, and
the four angles became four passes inside `code-reviewer.md`. Single runs
vary (each single run missed a different must-fix item); two runs are too
few to estimate a miss rate.

Also added after the test: angle 4 checks the docstring and comments of
every changed function and of every function whose callers or arguments
changed (both four-reviewer runs missed a stale docstring).
