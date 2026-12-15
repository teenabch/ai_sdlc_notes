# Week 1 — Tools & Commands

## claude.ai

| Action | How |
|---|---|
| New line without sending | `Shift-Enter` |
| Share an artifact | Artifact dropdown → copy link (free plan: not public; log in with the same account on the other device) |

## Prompt patterns

**One-shot intent (W1 D1).** The course's prompt, from the resources page:
```text
Build me a simple sales pipeline tracker [like a prototype of salesforce.com] that lets
salespeople look at deals they might close. Build it as an artifact I can open on my phone.
Each deal has a company name, contact, dollar value, and a stage. Show the deals by column,
let me move them between columns, and start with five example deals.
```

**Staged gates (W1 D1).** Send in order, reviewing the output between each. Why each works: [doc_pattern/](../doc_pattern/README.md).
```text
This is my intent:
<intent paragraph>
Do not start development yet. First, please write a detailed spec and get my OK.
```
```text
OK, that's approved. Don't start the build yet. First, please write a detailed plan with success criteria.
```
```text
OK, please start the build.
```

## Mis-heard transcript terms

| Transcript | Likely meaning |
|---|---|
| "cloud agents" | Cloud-hosted coding agents (a Week 2 topic), not "Claude agents". Confirm when covered |
