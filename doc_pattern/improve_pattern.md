# Improve Pattern (IMPROVE.md)

A post-mortem recipe the agent follows on every change, so that a mistake fixes the harness and not only the code. Its last step improves the recipe itself: recursive self-improvement.

## Purpose
Answers **what went wrong on this change, and what in the harness should change so it doesn't happen again**.
- **Stage:** Deploy (Anthropic AI-Native SDLC), after the review fixes and before the merge. Run it in the same session as the review, which still holds what went wrong. See [sdlc.md](../sdlc.md).
- **File:** `docs/IMPROVE.md`, committed as `Harness: improve`. Each run's changes are committed as `Deploy: harness improved`.
- **Linked from:** AGENTS.md ("follow it at Deploy, after the review fixes and before the merge").
- **Changes:** AGENTS.md, [REVIEW.md](review_pattern.md), the checks, and itself. For [STANDARDS.md](standards_pattern.md) it only suggests.

## Must contain
The course's version (W1 D4), four steps:

| Step | Does |
|---|---|
| 1. Look back | What went wrong on this change: the review's findings, what the person corrected, what the checks caught |
| 2. Correct what repeats | For a mistake that happened **twice**: a correction in AGENTS.md or REVIEW.md, or a suggested change to STANDARDS.md for the person. If a tool can catch it, add it to the checks instead |
| 3. Prune | Remove anything out of date |
| 4. Improve this file | So the next round makes a better change. **Always the last step** |

It changes the harness, not the product. It's inference-time learning: the agent rewrites markdown; nothing is trained.

## Good example
The course text, which the prompt asks the agent to create exactly, is in [Week1/Day4_summary.md §6](../Week1/Day4_summary.md#6-commands--prompts).

What the instructor's first run did (W1 D4, dark mode):
- Found that the plan told the builder to commit after each phase, against "leave the commits to me".
- Found the spec falling behind the code.
- Added rules to AGENTS.md and STATUS.md.
- Improved itself: where to look, a list of mistakes seen once (so the next run can spot a second one), report open review findings first, record each run in STATUS.md.

## Review checklist
- [ ] It ran after the review fixes, not before.
- [ ] Each new rule answers a mistake that actually happened on a change, and was seen twice, or is a check.
- [ ] Rules that a check now covers were removed.
- [ ] STANDARDS.md changes are only suggested to you.
- [ ] Read the IMPROVE.md diff itself (Source Control, the green lines): is the recipe better, not only longer?
- [ ] Is there anything *you* would add to the harness after this change?

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Fixing only the mistake | It recurs on the next change | W1 D4 |
| Correcting on the first sighting | The harness fills with one-off rules; the course waits for twice, or a check | W1 D4 |
| No memory of first sightings | "Twice" can never be detected across changes; both improved versions added a list | W1 D4 |
| Moving step 4 earlier, or dropping it | The recipe stops improving | W1 D4 |
| Running it before the review fixes | Lessons from the review are missing | W1 D4 |

## Prompt to generate it
```text
Create docs/IMPROVE.md with exactly this text, and add a line to AGENTS.md to follow it at Deploy, after the review fixes and before the merge. [IMPROVE.md text]
```
To run it, in the review's session:
```text
Follow docs/IMPROVE.md for this change. Leave the commits to me.
```

## Source
W1 D4: Part 1, harness discipline; Part 2, Deploy stage.

## From my own use
*Notes from running IMPROVE.md on Accountable. Not course content.*

- W1 D4 build, after one round: [plan_4/IMPROVE.md](../Week1/lecture_code/plan_4/IMPROVE.md) grew from four steps to seven, plus a Lessons list. It arrived at the same three changes as the instructor's (a list of first sightings, report open findings first, record the run in STATUS.md) and added:
  - "Don't commit: the owner commits this round's work with the change."
  - "Name any harness file you change in the change's `plan.md`, or the plan files check fails."
  - Prune lessons that a correction or a check now covers.
- Its first run built a check rather than a rule: `scripts/plan-files.mjs` fails `npm run check` if the branch changes a file the plan doesn't name. On its first run it found `Board.tsx`, which the review had missed.
- Lessons recorded for `dark-mode`: a stale code comment, a test exemption that matched by colour alone, and a Prettier failure on a new test file.
