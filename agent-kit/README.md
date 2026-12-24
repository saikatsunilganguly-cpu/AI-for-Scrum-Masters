# Agent Kit for Scrum Masters

**Bring an AI agent onto your team the way you'd bring on a new team member: with a goal, a role, a working agreement, and trust built one sprint at a time.**

Most guides to AI agents are written for founders or developers. This kit is written for the people in the middle: Scrum Masters, Delivery Managers, and Agile leads who want AI to take the repetitive admin off their plate so they can spend more time with their teams.

There's no code in here. Every agent is defined in plain English, in markdown, using language any Agile team already knows: Sprint Goal, Definition of Done, Working Agreement, and a Role Card. Paste these into Claude, ChatGPT, Copilot, or whatever agent platform your company uses.

---

## The idea in one line

> An agent is a team member, not a tool. Onboard it like one.

You wouldn't hand a new hire the keys to production on day one, give them five jobs at once, or skip telling them who they're working for. Agents are no different.

## What's inside

| File | What it's for |
|---|---|
| [`FRAMEWORK.md`](FRAMEWORK.md) | **The Agent Onboarding Canvas**: six parts that turn a vague idea into a well-defined agent, plus the 5-3-5 lens for checking it |
| [`AUTONOMY-LADDER.md`](AUTONOMY-LADDER.md) | How an agent earns more freedom, sprint by sprint, based on evidence rather than gut feel |
| [`templates/agent-charter.md`](templates/agent-charter.md) | A blank charter to define your own agent |
| [`agents/`](agents/) | Four ready-to-use Scrum Master agents |

## The four starter agents

| Agent | Job | Saves you |
|---|---|---|
| [**Sprint Scribe**](agents/sprint-scribe.md) | Drafts the end-of-sprint report for stakeholders | The Friday afternoon you spend copying numbers out of Jira |
| [**Blocker Radar**](agents/blocker-radar.md) | Spots stuck work and blockers before standup | Chasing people for updates |
| [**Retro Listener**](agents/retro-listener.md) | Groups retro feedback into themes and tracks whether actions get done | Hours of sticky-note sorting, and actions that quietly disappear |
| [**Backlog Gardener**](agents/backlog-gardener.md) | Flags backlog items that aren't ready for refinement | Refinement sessions spent fixing missing details |

Each one does exactly one job. That's on purpose (see *One Agent, One Lane* in the framework).

**Assistants vs. agents.** The [Retro Summary Assistant](../retro-summary-assistant/) and [Backlog Refinement Assistant](../backlog-refinement-assistant/) elsewhere in this repo are prompts you run yourself, when you choose to. The agents here are the next step: the same kind of work, running on its own schedule inside written guardrails, earning more freedom sprint by sprint. Start with the assistants. Move to an agent once a job passes the Three-Sprint Test.

## How to use this kit

1. **Run the Three-Sprint Test** (in `FRAMEWORK.md`) on the task you're thinking about. If it fails, don't build an agent. Keep doing the task yourself, or use a plain chat prompt.
2. **Copy a starter agent** or fill in `templates/agent-charter.md`.
3. **Paste the charter into your AI tool** as its instructions, or as a project or system prompt.
4. **Start at Rung 1 of the Autonomy Ladder.** Review everything it produces for at least one sprint.
5. **Promote it only on evidence.** Use the promotion criteria in `AUTONOMY-LADDER.md`.

## Why I built this

I've spent 15+ years in software delivery as a Scrum Master, Delivery Manager, and Engineering Manager. On one backend team, half our lead time was spent waiting for code review. Getting the team set up with AI and making learning it part of our regular check-ins cut that wait in half.

What I learned is that AI adoption is a people and delivery problem first and a technology problem second. The same habits that make a good team work (clear goals, clear roles, agreed ways of working, earned trust) are what make a good agent work.

My leadership principle is **5-3-5**. In one-to-ones it's a [cap on how much I talk](https://github.com/saikatsunilganguly-cpu/Scrum-Master-Playbook/blob/main/frameworks/5-3-5-relationship-framework.md). This kit uses the team-level version: the people doing the work come first, leadership and alignment sit in the middle, and stakeholders and customers close the loop. Every agent in this kit is measured against it. If it doesn't give time back to the team, it isn't worth building.

---

**Saikat (Sai) Ganguly** · Agile Delivery Manager · PMP, PMI-ACP, CSP-SM, A-CSM, SAFe RTE
[LinkedIn](https://www.linkedin.com/in/saikatsunilganguly/)

*Use it, adapt it, share it. If it helps your team, I'd love to hear how.*
