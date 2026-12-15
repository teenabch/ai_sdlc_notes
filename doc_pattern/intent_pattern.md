# Intent Pattern

## Purpose
Answers **why** build this and roughly **what**: the original idea and the business problem, stated briefly. It's the human's first responsibility in the AI SDLC.
- **Stage:** Plan (Anthropic AI-Native SDLC), where the intent document is written from several sources. See [sdlc.md](../sdlc.md).
- **Next in the chain:** [Spec](spec_pattern.md). See [README](README.md) for the full chain.

## Must contain
The course hasn't given a required list yet. The W1 D1 example covers:

| Element | In the example |
|---|---|
| What to build, with a familiar reference point | "a simple sales pipeline tracker… like a prototype of salesforce.com" |
| Who uses it and why | "lets salespeople look at different deals that they might close" |
| Delivery constraint | "build it as an artifact I can open on my phone" |
| Core data | "each deal has a company name, contact, dollars, and a stage" |
| Core behaviour | "show the deals by column, let me move them between them" |
| Starting data | "start with five example deals" |

Length: **one paragraph**. The instructor calls this succinct and "nicely articulated".

## Good example
> Build me a simple sales pipeline tracker, a tool like a prototype of salesforce.com, that lets salespeople look at different deals that they might close. Build it as an artifact I can open on my phone. Each deal has a company name, contact, dollars, and a stage. Show the deals by column. Let me move them between them and start with five example deals. *(W1 D1, paraphrased from the transcript; the exact text is on the course resources page)*

## Review checklist
*Not yet covered by the course.*

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Sending the intent straight to build | The app works but quietly drops requirements (no stage on new deals, poor mobile layout) | W1 D1 |

## Prompt to generate it
In W1 D1 the human writes the intent. To pass it on, label it and gate it:
```text
This is my intent:
<intent paragraph>
Do not start development yet. First, please write a detailed spec and get my OK.
```
The Anthropic SDLC has the intent document drawn from several sources (W1 D3 covers how).

## Source
W1 D1: both pipeline-tracker demos, and the "four human responsibilities" section.

## From my own use
*Notes from writing intents for Accountable. Not course content.*
