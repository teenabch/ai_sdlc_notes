# Business Needs → Solutions

The business needs of the user's **Accountable** domain, and what meets each one. The domain is still undecided, so the needs below are the generic small-business sales CRM needs from the course's intent. Re-cut this file once a domain is chosen.

The problem they come from (W1 D3 intent): a small business keeps its customers and sales in spreadsheets, inboxes and people's heads, and nobody can see at a glance which companies it deals with, who its contacts are, what's in the pipeline, what happened last with a customer or what needs doing next.

## Needs

### N1 — See and manage the sales pipeline
**Why the business cares:** Salespeople need to see which deals they might close, at what stage, and what the pipeline is worth.
**Implementation:** A pipeline board with six stage columns. You drag a card to change its stage or its place in a column. Board and column totals of value and expected revenue (value × the stage's probability of close) update as soon as a card moves. New deals can be added straight into a column. Won and Lost columns show the last 30 days. Late deals stand out.
**Evidence so far:** W1 D1 claude.ai prototype (throwaway). W1 D3 MVP: pipeline end-to-end and unit tests pass, including a stress check at 500 deals. The instructor checked a drag by hand: Qualified went from $420k to $462k.
**Status:** Built in the MVP; owner check pending.

### N2 — Know which companies and people we deal with
**Why the business cares:** Customer knowledge shouldn't live in one person's head or inbox.
**Implementation:** Organizations and Contacts tables with search, sort, paging, add, edit and delete. Contacts can be filtered by status (lead, qualified, customer). A global search in the top bar works from any screen. Deletes ask first, and say what happens to linked records.
**Evidence so far:** W1 D3 MVP: record and delete end-to-end tests pass. The instructor searched "Ortiz" by hand and found two contacts at different organizations.
**Status:** Built in the MVP; owner check pending.

### N3 — See what happened last with a customer
**Why the business cares:** Anyone picking up an account needs its history.
**Implementation:** Timelines on deal, contact and organization pages, newest first. They show activities (note, call, email) and automatic stage-change entries. A contact's timeline includes activity on deals where they're the main contact. An organization's timeline combines its contacts and deals; the intent interview added it so the problem statement would be met.
**Evidence so far:** W1 D3 MVP: timeline tests pass; checked by hand on the deal and organization pages.
**Status:** Built in the MVP; owner check pending.

### N4 — Know what needs doing next
**Why the business cares:** Follow-ups get forgotten when they live in someone's memory.
**Implementation:** Any activity can have a follow-up date. Follow-ups show on the dashboard as upcoming or overdue until marked done, which you can do from the dashboard or any timeline (and undo).
**Evidence so far:** W1 D3 MVP: timeline and dashboard tests pass.
**Status:** Built in the MVP; owner check pending.

### N5 — See how sales are going at a glance
**Why the business cares:** The owner needs revenue and pipeline health without building a spreadsheet.
**Implementation:** A dashboard with revenue won and deals won by month (range: 3, 6 or 12 months, or this year), open pipeline and expected revenue, a sales funnel by furthest stage reached, recent activity and follow-ups. Close probabilities are deliberately pessimistic (5% → 70%).
**Evidence so far:** W1 D3 MVP: dashboard and funnel tests pass; it matches the chosen mockup on screen.
**Status:** Built in the MVP; owner check pending.

### N6 — Own the data, start quickly, start clean
**Why the business cares:** One person must be able to try it with sample data, then switch to real records, without technical help or losing work.
**Implementation:** It starts with one command (`npm run dev`), Node and uv are the only prerequisites, and it works offline after the first run. Every change persists in a local SQLite file. `npm run seed` and `npm run empty` reset or clear the data, both asking first. Migrations keep data across schema changes. You back it up by copying one file.
**Evidence so far:** W1 D3 MVP: first-run, data-command and start tests pass on Linux; first run on Windows checked and fine. Mac untried.
**Status:** Built in the MVP; Mac check pending.

### N7 — Comfortable to use all day, in the user's preferred look
**Why the business cares:** A tool people keep open all day must suit them; some prefer a dark screen (W1 D4 intent: "some people prefer a dark screen"). Changing the look must not disturb anyone who liked it as it was.
**Implementation:** A "Dark mode" toggle at the foot of the sidebar on every screen. Light stays the default, and the choice is remembered in this browser, applied before the page draws so a reload never flashes light. Every colour is a token in one place; charts, dialogs, pickers, search, messages and the browser's own controls follow the mode. Dark text meets the same contrast rules (4.5:1).
**Evidence so far:** W1 D4: end-to-end tests for the toggle, reload, no flash, every screen and a contrast sweep in both modes; light mode matched pixel for pixel after every phase; screenshots of the dashboard and pipeline in both modes. `npm run check` and CI pass.
**Status:** Built. Owner check of the dark screenshots and native pickers pending. Three light-mode contrast shortfalls predate it and are with the owner.

## Reverse index

| Implementation | Needs |
|---|---|
| Deal model + Kanban stage view (W1 D1 prototype) | N1 |
| Pipeline board, drag and drop, live totals (MVP) | N1 |
| Organizations, Contacts, Deals tables + global search (MVP) | N2 |
| Delete warnings with linked-record counts (MVP) | N2, N3 |
| Timelines: deal, contact, organization (MVP) | N3 |
| Activities with follow-up dates (MVP) | N3, N4 |
| Dashboard: revenue, pipeline, funnel, follow-ups, recent activity (MVP) | N1, N4, N5 |
| Local SQLite, migrations, one-command start, seed and empty (MVP) | N6 |
| Dark mode toggle, colour tokens, contrast checks (W1 D4) | N7 |
