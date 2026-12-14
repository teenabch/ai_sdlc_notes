# Week 1 — Summary

## 1. Status
**In progress.** A scan-first recall layer for Week 1. Go to the day summaries for depth.

## 2. Week Theme
Getting ready for industry today: using coding agents as an individual (level 2) and consistently across a team (level 3). Recurring ideas: state the intent clearly, gate the agent's work with human-reviewed documents, and a human stays accountable.

## 3. The Week in One Page
*Written when the week is complete.*

## 4. Recall Cards

### W1 D1 — Welcome and the AI SDLC teaser
[Day1_summary.md](Day1_summary.md)

Coding agents move the bottleneck from writing code to reviewing and testing it, so the SDLC has to change. Even a chat-window version of intent → spec → plan → build gives a better result than a one-shot prompt.

| Concept | The one thing |
|---|---|
| Intent | A clear one-paragraph "what and why" is the human's first job |
| Staged prompting ⭐ | Spec, then plan with success criteria, then build: better output with no edits |
| AI SDLC | Same stage names as a classic SDLC; new work and documents inside each stage |
| Anthropic AI-Native SDLC | Plan → Design → Build → Test → Deploy → Maintain, looping back |
| Adoption levels | 1 autocomplete … 5 autonomous teams; higher isn't better |
| Hiring today | Levels 2–3 (~70/30); seniors weighted to level 3 |
| Human role | Intent, judgment, taste, accountability |

**Remember**
- A working prototype isn't production software.
- "ADLC" means two things. Ask which one.
- Vendor SDLCs also pitch the vendor's products.
- Most market numbers today were unsourced; hold them loosely.
- Homework: skim Anthropic's AI-Native SDLC playbook before W1 D3.

## 5. Traps That Bite

| Trap | What makes it silent | Day |
|---|---|---|
| One-shot build drops requirements | The app works and looks finished; the missing pieces (stage on new deals, mobile layout) only show if you check against the intent | W1 D1 |
| Demo mistaken for production | A prototype runs fine, which hides missing tests, security and maintainability | W1 D1 |

## 6. Gaps to Revisit

**Answered**

| Question | Resolution |
|---|---|
| — | — |

**Open**

- 🔴 Pick a business domain for Accountable.
- 🟡 Full Anthropic AI-Native SDLC: documents, gates, hooks (W1 D3). Harness engineering (later in Week 1). Avoiding "drowning in code reviews" (promised across the course).
- 🟡 AWS AI-DLC v2 and Atlassian playbook details (Week 2).
- 🔵 Sources behind the Day 1 statistics (PRs +76%, 5× review time, 25% slop).
