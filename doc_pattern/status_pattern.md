# Status Pattern

## Purpose
Answers **where does the work stand, how do I run it, and what's next**. The agent keeps it current after every piece of work, and the human reads it. In Maintain it also collects ideas that feed the next intent.
- **Stage:** Every stage, kept current by the agent. It is the deliverable for Maintain (Anthropic AI-Native SDLC), where you are back in the product-owner hat. See [sdlc.md](../sdlc.md).
- **File:** `docs/STATUS.md`, linked from AGENTS.md, which tells the agent to update it (W1 D2). Ideas are committed as `Maintain: ideas for later`.
- **Feeds:** the next [intent](intent_pattern.md). See [README](README.md) for the full chain.

## Must contain
From W1 D3. The course's starting file says only that the project hasn't started. By the end of the day it holds:

| Section | Holds |
|---|---|
| Where it stands | One paragraph on the current state and who it's with, plus what hasn't been tried |
| Done | One line per finished deliverable, linking to the document it produced |
| Next | What's waiting, and on whom |
| How to run | The documented start command and data commands, written for a non-technical user (required by the intent) |
| Review findings | Issues from the review, recorded before they're fixed |
| **Ideas for later** | One line per thing noticed while using the app; input to future plans |

## Good example
Your own: [Week1/lecture_code/plan_3/STATUS.md](../Week1/lecture_code/plan_3/STATUS.md). It has Done lines for each stage, a "How to run" section for someone non-technical, and a note that Mac and Windows are untested.

## Review checklist
- [ ] The agent updated it at each stage. Check it in each diff before committing.
- [ ] "How to run" works for someone new to the app.
- [ ] Anything untested is written down (e.g. untested platforms).
- [ ] Ideas for later come from using the app as its real user would.

## Anti-patterns
*Not yet covered by the course.*

## Prompt to generate it
The agent maintains it because AGENTS.md says so. To add ideas in Maintain:
```text
Here's what I noticed using the app: [your notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
```

## Source
W1 D2: AGENTS.md points to STATUS and asks the agent to update it. W1 D3: used at every stage; Ideas for later in Maintain.

## From my own use
*Notes from keeping STATUS for Accountable. Not course content.*
