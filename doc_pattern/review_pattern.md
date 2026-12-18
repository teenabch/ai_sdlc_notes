# Review Policy Pattern

## Purpose
Answers **what must be true before this change merges**. It is the human's policy for the final review before deploy, and an agent reviews the branch against it. It isn't a coding standard: those are in [STANDARDS.md](standards_pattern.md), which a pass checks against, and in the check command (W1 D4).
- **Stage:** Deploy (Anthropic AI-Native SDLC). You wear the reviewer and release-manager hats and bring accountability. See [sdlc.md](../sdlc.md).
- **File:** `docs/REVIEW.md`. The fixes it leads to are committed as `Deploy: review fixes`.
- **Previous:** [Plan](plan_pattern.md) and the build. **Next:** [IMPROVE.md](improve_pattern.md), CI, then the human merges. See [README](README.md) for the full chain.

## Must contain
From W1 D3:

| Section | Holds |
|---|---|
| Scope and role | Every change is reviewed before it merges; the reviewer **reports only** and changes no code |
| **Passes** | A separate pass for each concern: **Bugs** (including when things go wrong), **Security** (no exposed secrets or personal data, nobody can do what they shouldn't), **Matches spec.md and plan.md** (nothing missing, nothing extra) |
| **Important** | What blocks the merge: breaks behavior that should work, leaks data, or breaks a rule in AGENTS.md |
| **Nits** | Small points such as style or naming; don't block; **at most five** per review, so the report stays readable |

Added in W1 D4:
- A line to **flag code that `spec.md` doesn't describe**, so the living spec can't fall behind.
- A line to **check changes against `STANDARDS.md`**.
- IMPROVE.md may add corrections here for a mistake seen twice.

## Good example
The course's policy, in full in [Week1/Day3_summary.md §5](../Week1/Day3_summary.md#5-commands--prompts). The same text is in [Week1/lecture_code/plan_3/REVIEW.md](../Week1/lecture_code/plan_3/REVIEW.md).

What it caught in the instructor's first round:
- one security issue (a localhost edge case);
- real bugs (too much data, closing something in a certain state);
- five nits. One was that searching for revenue won also matched companies with "won" in their name.

## Review checklist
- [ ] You wrote it, or deliberately adapted the course's version. It's your judgment about what matters.
- [ ] Each pass is separate, so security isn't skimmed inside a bug hunt.
- [ ] "Important" is defined so that the reviewer can apply it without asking you.
- [ ] Nits are capped.
- [ ] Running it: a fresh session (`/clear`), report only, skip style. Have the findings fixed. Review again until there's nothing Important left (the instructor ran three rounds).
- [ ] Spot-check the fixes yourself, then run the full check command before merging.
- [ ] In the same session, follow IMPROVE.md before the merge (W1 D4).

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Letting the agent write the review policy | The policy stops expressing your judgment about what matters | W1 D3 |
| A reviewer that also fixes | Findings and changes blur; you can't see what was wrong | W1 D3 |
| Uncapped nits | A long report hides the Important findings | W1 D3 |
| One review round | Fixes can introduce new problems; review again until it's clear | W1 D3 |
| The agent merges | The accountable human must pass the production gate | W1 D3 |

## Prompt to generate it
The human writes the policy. Prompts to run it:
```text
Review this branch against main with docs/REVIEW.md. Report only, skip style.
```
```text
Record these issues in docs/STATUS.md, then fix them all, including the nits, and test again. Extend the tests to cover these and anything similar in other areas.
```

## Source
W1 D3: the Deploy stage on Accountable. The policy text is in [Week1/lecture_code/week1day3.md](../Week1/lecture_code/week1day3.md). W1 D4: the spec and standards lines, and IMPROVE.md after the review.

## From my own use
*Notes from writing and running review policies for Accountable. Not course content.*

- W1 D3 build: I used the course's policy unchanged. The fixes it led to are recorded in [plan_3/STATUS.md](../Week1/lecture_code/plan_3/STATUS.md): page links past the last page, the seconds in an activity's time, the close date restored in the deal form, and two backend tidy-ups.
- W1 D4 build: after the dark-mode round, IMPROVE.md pointed the plan pass at the plan's Proof table. A new `plan files` check then found `Board.tsx`, changed but not named in the plan, which the review had missed. A check caught what the review didn't.
