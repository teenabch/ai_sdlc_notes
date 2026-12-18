# Standards Pattern (STANDARDS.md)

Your coding standards in your own words: the taste a tool can't check. Standing context, like AGENTS.md. The agent reads it and the review checks changes against it, but only a person changes it.

## Purpose
Answers **how do I want code written in this repo**: what you like, what you won't accept and what good looks like.
- **Stage:** Not tied to one stage. It's read in Build and checked in Deploy's review. It was written in W1 D4 as part of the harness (enforced standards).
- **File:** `docs/STANDARDS.md`, committed as `Harness: coding standards`.
- **Linked from:** AGENTS.md (a pointer) and [REVIEW.md](review_pattern.md) (a line to check changes against it). [IMPROVE.md](improve_pattern.md) may *suggest* changes to it for the person to make.

## Must contain
From W1 D4:
- **Style and taste only.** Anything a tool checks (format, lint, cyclomatic complexity, types, secrets, coverage) goes in the check command, not here.
- What you like, what you won't accept, and what good looks like, **in your own words**. A short file is fine.
- It can be your own standards or your team's existing coding guidelines.

## Good example
The instructor's points (W1 D4):
- Be thoughtful about naming, so the code reads itself.
- Don't over-comment. Comment the *why*.
- Clean abstractions with separation of concerns.
- Avoid brittle tests tied to implementation details.

Other examples he gave:
- Delete code rather than commenting it out; git keeps the history.
- No abstraction until there are a few cases that warrant one; early abstraction over-engineers.

## Review checklist
- [ ] You wrote it. It's your taste or your team's, not the agent's.
- [ ] Nothing in it is something a tool already enforces.
- [ ] Each point is concrete enough for a reviewer to judge a change against it.
- [ ] AGENTS.md points to it, and REVIEW.md checks against it.
- [ ] The agent was told not to change it.

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Letting the agent write it | It stops being your taste | W1 D4 |
| Repeating what the linter checks | Two places for the same rule, and the file grows without adding judgment | W1 D4 |
| Letting the agent edit it during improvement | Standards drift without the person deciding; IMPROVE.md only suggests | W1 D4 |

## Prompt to generate it
You write it by hand (in VS Code: right-click `docs` → New File). Then:
```text
Point to docs/STANDARDS.md from AGENTS.md, and add a line to docs/REVIEW.md to check changes against it. Don't change docs/STANDARDS.md.
```

## Source
W1 D4: Part 1, enforced standards.

## From my own use
*Notes from writing standards for Accountable. Not course content.*

- W1 D4 build: [plan_4/STANDARDS.md](../Week1/lecture_code/plan_4/STANDARDS.md), 11 numbered rules. AGENTS.md points to it and REVIEW.md checks every change against it ([plan_4/STATUS.md](../Week1/lecture_code/plan_4/STATUS.md)).
- **Shared with the instructor's:** careful naming, comments mostly for the why, separation of concerns without early abstraction, delete unused code rather than commenting it out, test behavior not implementation details.
- **Added by me:**
  - short functions with one purpose each;
  - a docstring on every Python file, class and function, with parameters and return value;
  - avoid overly defensive code: handle exceptions only when necessary;
  - Python: always `uv run`, never `python3`;
  - TypeScript: strict mode, never `any`;
  - a short README with no emojis.
- **It showed up in the build.** The dark-mode plan handles an exception in exactly one place, storage that throws, and says so: "This is the one place where handling the exception is needed."
- **Rules a tool could enforce instead** (the course's split: taste here, checkable rules in `npm run check`):
  - never `any`: ESLint's `no-explicit-any`, and `strict` in `tsconfig`;
  - docstrings: ruff's `D` rules;
  - short functions: partly covered by the complexity cap of 15.

  Worth moving into the checks, or having IMPROVE.md propose it the second time one is broken.
- **Rules that might belong elsewhere.** `uv run` is a tooling rule for the agent, so it could go in AGENTS.md. "README short, no emojis" is about docs, not code. Several rules are phrased as "never" or in capitals, against the W1 D2 advice to phrase rules as what to do.
