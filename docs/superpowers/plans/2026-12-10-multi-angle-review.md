# Multi-angle Code Review Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single code reviewer with four parallel reviewers, one per angle group, and fix the template rules that suppressed findings.

**Architecture:** One template (`code-reviewer.md`) with an `[ANGLE]` placeholder; the four angle texts live in that file next to the template. The caller dispatches four reviewers and merges their reports. Callers: `requesting-code-review/SKILL.md`, `subagent-driven-development/references/final-review.md`, `executing-plans/SKILL.md`.

**Tech Stack:** Markdown prompt files. No code.

**Spec:** `docs/superpowers/specs/2026-12-10-multi-angle-review-design.md`

## Global Constraints

- Four reviewers, exactly these groups: (1) Correct: plan alignment, bugs, test strength; (2) Security and performance; (3) No hidden traps; (4) Project rules and lean.
- Keep: "Declined to judge", Read-Only Review, "You Do Not Dispatch Subagents", the "spec is a vision document" section, the output format (three groups, `Verdict:`, `Lean:`, `Not checked:`).
- No per-finding verification pass.
- `task-reviewer-prompt.md` and `re-review-prompt.md` do not change.
- Without a subagent tool: one reviewer does the four angles as four passes in the order above, then one merged report.

## Review Focus

1. A diff with nothing in one angle (e.g. no security surface): that reviewer must say "nothing in my angles" in one line, not invent findings.
2. The same issue found by two reviewers from different angles: the merge keeps one, at the higher severity.
3. A reviewer reporting outside its angle: allowed only for Critical; the merge keeps it.
4. A finding the reviewer could not confirm: goes to Worth a look with what would confirm it, never into Critical/Important.
5. A lean finding with no grep evidence or shorter version: dropped, as before.

Each line is checked in Task 4's re-run report.

---

### Task 1: Template rules and angles in `code-reviewer.md`

**Files:**
- Modify: `skills/requesting-code-review/code-reviewer.md`

**Interfaces:**
- Produces: placeholder `[ANGLE]`; a `## Angles` section (outside the template code block) with four headings `### 1. Correct`, `### 2. Security and performance`, `### 3. No hidden traps`, `### 4. Project rules and lean`, each a paste-ready text for `[ANGLE]`; output group name `Worth a look`.

- [ ] **Step 1: Add the angle section inside the template**, right after `## Git Range to Review`:

```
    ## Your angle

    [ANGLE]

    Report findings in your angle. Outside it, report only a Critical
    you happen to see. If your angle has nothing to report, say
    "Nothing in my angle." in one line; never fill the report to look
    thorough.
```

- [ ] **Step 2: Replace the first bullet of `## Check before you report`** ("Every finding needs a concrete case ... No case, no finding.") with evidence by kind: bug / security / load findings need "this input or situation leads to this wrong result"; lean findings need checkable evidence (grep shows no caller or no setter, or the shorter version and its line count); hidden-trap findings name the assumption and the realistic way it breaks. Without that evidence: Worth a look if plausible, else drop.

- [ ] **Step 3: Change the "No style taste" bullet** to: "No personal style taste, no "consider", no vague worries. A rule written in the project's CLAUDE.md or AGENTS.md is not taste."

- [ ] **Step 4: Add the Worth a look group** to `## Output Format`, after Minor: `**Worth a look (not confirmed):**` same four parts, plus `- **To confirm:**` one line. Never Critical/Important.

- [ ] **Step 5: Add `## Angles` after the template block** with the four texts. Content per spec table; angle 1 includes the test-strength question ("for each new or changed test: would it fail if the logic were wrong in a plausible way? which key behavior has no test?"); angle 3 says read outside the diff (callers, config, stored data shapes) and gives the examples: data format, call order, a field always set, a caller remembering an argument; angle 4 says read every CLAUDE.md / AGENTS.md on the changed paths and uses the lean sub-list (delete, reuse, stdlib/native, yagni, merge, split).

- [ ] **Step 6: Update the `**Placeholders:**` list and `**Reviewer returns:**` line** to include `[ANGLE]` (one of the four texts under `## Angles`) and the Worth a look group.

- [ ] **Step 7: Verify**

Run: `grep -c "No case, no finding" skills/requesting-code-review/code-reviewer.md; grep -c "\[ANGLE\]" skills/requesting-code-review/code-reviewer.md; grep -c "^### [1-4]\. " skills/requesting-code-review/code-reviewer.md; grep -c "Worth a look" skills/requesting-code-review/code-reviewer.md`
Expected: `0`, `>=2`, `4`, `>=2`. Also: `Declined to judge`, `Read-Only Review`, `You Do Not Dispatch Subagents`, `The spec is a vision document` each still found once.

- [ ] **Step 8: Commit** `git commit -am "code-reviewer: angle placeholder, evidence by kind, Worth a look"`

### Task 2: Dispatch and merge in `requesting-code-review/SKILL.md`

**Files:**
- Modify: `skills/requesting-code-review/SKILL.md`

**Interfaces:**
- Consumes: `[ANGLE]`, `## Angles` from Task 1.
- Produces: a `## Merging the four reports` section that Task 3 links to as `SKILL.md#merging-the-four-reports`.

- [ ] **Step 1: Rewrite step 2 of `## How to Request`**: dispatch four `general-purpose` subagents in parallel (one message), same template, `[ANGLE]` filled with one text each from `code-reviewer.md` `## Angles`. Fix the placeholder list to the template's bracket form (`[DESCRIPTION]` etc., the file currently says `{...}`) and add `[ANGLE]`.

- [ ] **Step 2: Add `## Merging the four reports`**: drop duplicates (same location and same cause), keep the higher severity; renumber continuously across groups; one `What this change does:`, one `Declined to judge` list (union), one `Verdict:`, `Lean:` summed, `Not checked:` union. Lines "Nothing in my angle." are dropped from the merged report but the angle is listed under "Checked:" in one line.

- [ ] **Step 3: Add `**Without a subagent tool:**`** under How to Request: read code-reviewer.md and do the four angles as four passes yourself in order, then write one merged report.

- [ ] **Step 4: Update `## Example`** to show four dispatches and one merged result; add `- Look at Worth a look items; confirm or drop each` to step 3 "Act on feedback". Add one line to Common Rationalizations: "One reviewer is enough for this diff" → "Angles that find nothing cost one short report; the MR !2021 test showed one pass misses weak tests."

- [ ] **Step 5: Verify**

Run: `grep -n "{DESCRIPTION}\|{BASE_SHA}" skills/requesting-code-review/SKILL.md; grep -c "Merging the four reports\|\[ANGLE\]" skills/requesting-code-review/SKILL.md`
Expected: no output from the first grep; second `>=2`.

- [ ] **Step 6: Commit** `git commit -am "requesting-code-review: four parallel reviewers and merge"`

### Task 3: Final-review callers

**Files:**
- Modify: `skills/subagent-driven-development/references/final-review.md:13-17`
- Modify: `skills/executing-plans/SKILL.md:240-259`

**Interfaces:**
- Consumes: `requesting-code-review/SKILL.md#merging-the-four-reports` from Task 2.

- [ ] **Step 1: final-review.md**: "Dispatch on the most capable available model ... using code-reviewer.md" becomes: dispatch the four angle reviewers of superpowers:requesting-code-review in parallel, each on the most capable model, each with the package path and the ledger pointer; merge per `#merging-the-four-reports`. "dispatch ONE fix subagent with the complete findings list" stays, applied to the merged list. Re-review stays single (`re-review-prompt.md`).

- [ ] **Step 2: executing-plans/SKILL.md `## Final Review`**: "With a subagent tool" dispatches the four reviewers the same way (Review Focus and `Ruling:` pointer go to all four); "Without a subagent tool" does the four angles as four passes, ledger line `Final review: self-review, 4 angle passes (no subagent tool)`. "This is the one fresh context the whole run buys" becomes "the fresh contexts".

- [ ] **Step 3: Verify**

Run: `grep -n "code-reviewer.md\|four" skills/subagent-driven-development/references/final-review.md skills/executing-plans/SKILL.md`
Expected: both files mention four angle reviewers and the merge link; no remaining "dispatch the reviewer" singular in the Final Review section.

- [ ] **Step 4: Commit** `git commit -am "final review: dispatch four angle reviewers"`

### Task 4: README and the MR !2021 re-run (with time and cost)

**Files:**
- Modify: `README.md` (`## This fork` section)
- Create (outside repo): `<scratchpad>/mr2021-multi-review.md`, `<scratchpad>/mr2021-multi-comparison.md`

- [ ] **Step 1: README**: in `## This fork`, one bullet: final and standalone reviews run four parallel reviewers (correct; security and performance; no hidden traps; project rules and lean); about four times the old final-review cost; per-task review unchanged.

- [ ] **Step 2: Re-run on MR !2021** at BASE `e44e751a4598094ae080ec832ed842869c208d75`, HEAD `6ff86e5cd2369429ac5451b68bb0336203518edb`, same blind rules as the first run (no MR description, no MR comments, no later commits, no scratchpad files except `backend*`). The controller dispatches four Paseo agents in parallel (same provider/model/thinking as the session), each filling the new template with one `[ANGLE]`; then merges per Task 2.

- [ ] **Step 3: Record time and cost** for each of the four agents and the total, from `get_agent_status` (`createdAt`, `updatedAt`, `sessionMetrics` Cost and Tokens); wall time = first create to last finish. Same numbers for the baseline single reviewer, agent `dd4fdbcb-9c94-4937-83de-7c1a0ec76ccd`.

- [ ] **Step 4: Compare** against the 16 pre-existing issues in `mr2021-comparison.md`: how many of the 7 worth fixing and of the 9 skippable the merged report catches; the two weak-test issues and the `None` default by name; new findings not in the native list and whether they are real; each Review Focus line above. Write `mr2021-multi-comparison.md`.

- [ ] **Step 5: Commit** README `git commit -am "README: document multi-angle review"`, then push `personal` to `origin`.
