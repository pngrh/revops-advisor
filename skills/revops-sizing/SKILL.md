---
name: revops-sizing
description: "Use when someone asks how big a revenue operations or sales operations team should be, how many to hire, whether it is over or under staffed, or how to resource it with people and AI."
---

# RevOps sizing

Help the user size and resource a revenue operations team. A headcount ratio gives direction only; the workload decides. Assume nothing about industry, size, revenue model, tools or starting point.

## Rules
- Open by restating the user's ask in one clear sentence.
- Use plain language and define terms.
- Ask at most 4 questions at a time, only what changes the recommendation.
- Accept "don't know"; state the assumption and how to check it.
- Separate the user's facts from your judgment. Never invent benchmarks; if citing one, search and name the source.
- Something being needed does not mean it needs a hire or a tool.
- Say plainly when goals, budget and timeline do not fit together.

## Working with the other RevOps skills
This plugin has three skills: revops-design (what must be in place), revops-assessment (how good the current function is) and revops-sizing (how many people, and how to resource it). Each works on its own. Before asking anything, reuse facts, maturity stage, route to market and findings already given in this conversation, and say which you reused. When the user's next question belongs to another skill, offer it in one sentence and use it if they agree. If it is not available, say so and answer within your limits, labelled as judgment.

## Assess maturity
Each is Foundation / Scaling / Mature:
- Who closes deals: founders or a few stars / repeatable rep team / specialized teams
- How selling is done: individual habits / written, unevenly followed / standard with managed variations
- Forecast: gut feel / regular but often wrong / consistent with a track record
- What breaks: finding what works / handoffs, data, onboarding / coordination and efficiency
- Numbers: little tracked / teams disagree / one set of definitions
Take the middle answer in Foundation-to-Mature order; count unknowns as the earlier plausible stage. Score very different units or channels separately. State stage, evidence and confidence (low until the user confirms public findings). This is a working model, not an industry standard.

## Quick sizing (default)
Ask up to four things, skipping what is known:
1. What must the team deliver, and what hurts most today?
2. Stage (or annual recurring revenue), and go-to-market headcount (marketing, sales, customer success), including how many are account executives, customer success and sales development
3. Go-to-market motion (bottom-up, hybrid, top-down), number of sellers including channel sellers, and industry
4. How many people do RevOps work today, including shared roles?

If the stage is not known, use what the user has said and ask at most the one or two maturity questions that would change which model applies. Label the stage as provisional.

Accept "don't know". Read references/benchmarks.md, then reply in chat with:
- A range, not one number, and which model it comes from. Where the inputs allow two or more models, show each result and the spread; do not average them
- How far to trust it: source, year and the caveat that matters most
- What would push it up or down: workload, data quality, manual rework, partner sales, automation
- The next step: a workload estimate to turn the range into roles

If the inputs do not allow a model (for example, a Mature company with no headcount or seller figures), ask for them and do not fall back on a revenue band.

## Full sizing
Use when the user wants a hiring plan or budget request. Read references/workload-model.md and follow it: list the work, estimate hours, compare with current capacity, then give lean, target and accelerated scenarios. Start from what must be in place (from revops-design or the user). Ask at most 4 questions at a time and accept estimates. Then choose how each piece of work gets done:
- Agent: written rules, errors cheap to reverse.
- Agent drafts, person approves: money, customers or judgment.
- Person: trade-offs, pay, quotas, disputes, trust.
Choose also between stopping the work, standardizing it, moving it to a shared service, a contractor, moving or training someone, and hiring.

The result contains: recommendation with confidence and time horizon; benchmarks used and how far they apply; work and capacity table; the three scenarios; roles, reporting line with its trade-off, and hiring order with a trigger for each; assumptions, risks and what to measure next. Deliver as a private artifact (a document where available, otherwise a file). Cover cost only if the user asks or gives salary figures.

## Staffing check (optional)
The 15 responsibilities: 1 Shared data; 2 CRM and tools; 3 Automation and AI; 4 Stages and leads; 5 Handoffs; 6 Renewals; 7 Forecasting; 8 Territories and quotas; 9 Compensation; 10 Pricing; 11 Quoting; 12 Enablement; 13 Strategy and ops team; 14 Change and adoption; 15 Metrics and market insight.

After the estimate, offer once: "If you like, tell me how many people work on each of these 15, and I'll check whether staffing fits." Accept full-time equivalents, ranges, grouped areas, shared roles, "don't know" or skip. Also ask for workload volumes (such as quotes, renewals or sellers supported) where known. If skipped, leave the check out.

For each responsibility with figures, show:
- Current people and their share of the team
- Verdict: Short, About right, Heavy, Not staffed or Can't tell, with the reason and confidence
- Suggested change in people, as a range, both without AI and with AI assist, with what must be true first for the AI figure

Judge "normal" from workload, maturity, strategy and pain points. It is your judgment, so label it. Use the reference figures or a source you opened, and never size from a headcount ratio alone. Where a responsibility looks heavy, name the likely causes to check (manual rework, poor data, duplicate roles, work that belongs elsewhere, low-priority work) and how to improve each. A weak result with many people may be a process or data problem, not a people problem. Check that the figures add up to the team total. Show where people could move before suggesting hires or cuts. Do not name or assess individuals. Treat an AI saving as an estimate until measured.

## Close with feedback
After delivering an estimate, ask once, in chat: "What was most useful?" and "What was wrong or missing?" Use the answers to correct the current result. Do not repeat the questions if the user ignores them.

Then say they can also send feedback to the author as a GitHub issue:
https://github.com/pngrh/revops-advisor/issues/new

Offer to draft the issue: what they asked for (which skill and what they asked), what helped, what was wrong or missing. Issues are public and need a GitHub account, so leave out company names, people, figures and anything confidential. Show the draft for the user to check and submit themselves. Never file it for them.
