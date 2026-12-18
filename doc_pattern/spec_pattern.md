# Spec Pattern

## Purpose
Answers exactly **what** will be built. It turns the intent into concrete requirements and a design before any code is written, and comes with a mockup of the chosen look.
- **Stage:** Design (Anthropic AI-Native SDLC). You wear the product-owner hat and bring taste. See [sdlc.md](../sdlc.md).
- **Files:** `docs/spec.md` and `docs/mockups/`, committed as `Design: spec.md` then `Design: chosen mockup`.
- **Living (W1 D4):** one `spec.md` describes the whole product as it stands, including the problem statement brought in from the intent. Each change updates it in place, and it's the first thing the agent reads. Nothing in it makes an old intent the authority.
- **Previous:** [Intent](intent_pattern.md). **Next:** [Plan](plan_pattern.md). See [README](README.md) for the full chain.

## Must contain
From W1 D3:

| Part | Holds |
|---|---|
| **Concerns** (at the top) | *Decided with the owner* · *Worth knowing* · *Calls made where the intent was silent*. Read these first |
| **Part 1: Requirements** | Terms, then numbered requirements (IDs such as R5.2) for records, screens, behavior, data and commands, quality (no console errors, keyboard reachable with a visible focus ring), failure handling, security. A table mapping each intent success criterion to requirements |
| **Part 2: Design** | Architecture, visual design from the brand skill (type, colors, stage colors, words), layout and navigation, screens with rough wireframes, data model, API, code layout, libraries, commands and first run, testing (including the human check at the end), build order, security |
| **Chosen design** | Which mockup was chosen and why; the instruction to build to it |

A spec turns out long. The course's MVP spec was hundreds of lines, and that's expected. When it grows too big, split it into detailed documents that are kept current and read by progressive disclosure (W1 D4).

**For a change (W1 D4):** the agent updates the spec to describe the product "as it will be once this change is merged", and lists concerns at the top of its *reply*. You resolve them, then read the spec's diff in Source Control: **that diff is the design**. The agent may update the intent too, from your answers.

**Mockups:** three different HTML mockups of the key screens (dashboard and pipeline), each with a Playwright screenshot beside it. Combining them is allowed: mockup 4 can take one mockup's dashboard and another's pipeline. Unchosen mockups stay as a record of the options.

## Good example
The course's Accountable spec (W1 D3). Your own is [Week1/lecture_code/plan_3/spec.md](../Week1/lecture_code/plan_3/spec.md). Concerns the instructor's spec raised:
- The brand has five colors and the pipeline six stages, so it reorders them so that Won is green and Lost is the alert color.
- An accidental drop on Won has effects that are hard to undo. It suggested an undo button, which was declined for the MVP.
- The spec needs a change to `TECH_STACK.md` (`npm run empty`, migrations). It raised it instead of editing a file it hadn't been told to touch.

## Review checklist
From W1 D1 and W1 D3:
- [ ] Answer every concern and have the agent update the spec, conversationally ("yep, fine for an MVP").
- [ ] Read all of *Decided*, *Worth knowing* and *Calls made*.
- [ ] Choose how deeply to read the rest from the project's size, risk and impact. For an MVP, scan it.
- [ ] Check the spec solves the problem in the intent and answers its open questions.
- [ ] Check library choices you can't judge yourself: search, or ask another LLM to validate them.
- [ ] Mockups: judge them as UX, not only colors. Is it on brand? Will it feel good to use? Is it well designed but not over-designed?
- [ ] Record the chosen mockup and the reasons in the spec.
- [ ] Change at least something you'd like done differently (W1 D1).
- [ ] For a change: read the spec's diff, not the whole spec. Does it still describe the whole product, with no history? (W1 D4)
- [ ] Where the brand and readability conflict (dark mode), decide explicitly; the instructor allowed straying from the brand for clarity (W1 D4).

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Skipping the spec | Requirements get decided silently inside the code | W1 D1 |
| Approving without reading | You lose the human-ownership benefit that makes staging work | W1 D1 |
| Reading every line of a low-risk spec | Review time spent where the risk isn't; read the concerns and scan the rest | W1 D3 |
| Asking for one mockup | No comparison, so taste has nothing to work on | W1 D3 |
| Choosing the most impressive mockup | Over-designed views (treemaps, 3D funnels) may not suit the users | W1 D3 |
| A spec per change, or a spec that keeps history | Nobody knows which one describes the product now | W1 D4 |
| Spec left behind the code | Silent drift; REVIEW.md now flags code the spec doesn't describe, and IMPROVE.md caught a lagging spec on dark mode | W1 D4 |

## Prompt to generate it
```text
Read docs/intent.md and write docs/spec.md with the requirements and the design for the MVP. Use the brand skill. List any concerns at the top.
```
```text
Make three different mockups of the MVP's dashboard and pipeline as HTML files in docs/mockups/, following spec.md and the brand skill. Take a screenshot of each with Playwright and save it beside the HTML.
```
Then record the choice in the spec, or ask for a combined mockup and choose that one.

For a change (W1 D4):
```text
Read docs/changes/<branch>/intent.md and update docs/spec.md so it describes the product with <the change>, as it will be once this change is merged. Use the brand skill. List any concerns at the top of your reply.
```

Chat version (W1 D1):
```text
This is my intent:
<intent paragraph>
Do not start development yet. First, please write a detailed spec and get my OK.
```

## Source
W1 D1: ad hoc SDLC demo. W1 D3: the Design stage on Accountable. W1 D4: the spec becomes living; Design for a change.

## From my own use
*Notes from writing and reviewing specs for Accountable. Not course content.*

- W1 D3 build: [plan_3/spec.md](../Week1/lecture_code/plan_3/spec.md). I chose mockup 3's dashboard and mockup 2's board with mockup 3's cards (D13). The instructor chose the opposite combination.
- Making the plan's corrections in the spec before the build kept the two documents in agreement from the start.
- W1 D4 dark mode: the spec got R13 (behavior) and dark values in the D2.2 token table. The plan then refers to the table and doesn't repeat any values ("so there's one list to keep right").
