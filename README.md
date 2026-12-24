# AI for Scrum Masters

> Practical, governed ways for Scrum Masters to use AI to spot delivery risk earlier, run sharper retrospectives and refine backlogs faster, without handing judgement to a machine.

**Maintained by Saikat Ganguly** · Manager, Agile Delivery · PMP · PMI-ACP · CSP-SM · A-CSM · SAFe RTE · Nebius AI Leader
Built from delivery work in banking, retirement & wealth, and eCommerce/billing teams.

---

## Why this repository exists

Most "AI for Agile" content is a list of clever prompts. That isn't the hard part. The hard part is:

1. **Knowing which signals matter** before you ask the AI anything.
2. **Keeping sensitive data out** of tools that shouldn't have it (especially in regulated industries).
3. **Keeping the human conversation human.** AI prepares the Scrum Master. It never replaces the conversation with the team.

My operating rule: **AI does the reading. The Scrum Master does the listening.**

## What's inside

| Toolkit | Problem it solves | Time saved (typical) |
|---|---|---|
| [Sprint Risk Detector](sprint-risk-detector/) | Risks surface in week 2, when it's too late to act | Mid-sprint risk scan in ~10 min instead of ~45 |
| [Retro Summary Assistant](retro-summary-assistant/) | Retro notes pile up; patterns across sprints get lost | Theme analysis across 6 sprints in one pass |
| [Backlog Refinement Assistant](backlog-refinement-assistant/) | Stories arrive vague, oversized, untestable | Pre-refinement quality check before the session |
| [Prompt Library](prompt-library/) | Blank-page problem for 7 recurring Scrum Master jobs | 68 prompts |
| [Agent Kit](agent-kit/) | "We want AI agents, but how do we trust them?" | Four ready-to-use agent charters, the Agent Onboarding Canvas and the Autonomy Ladder |
| [Responsible AI Guardrails](guardrails/responsible-ai-for-agile-teams.md) | "Can I paste this into ChatGPT?" | Clear red/amber/green data rules |
| [Case study: halving review wait time](case-studies/reducing-review-wait-with-ai.md) | Real outcome from AI adoption on a billing team | Evidence, not theory |

*Time savings are my own working estimates from using these approaches; your mileage will vary.*

## From assistant to agent

The assistants and prompts in this repo are things you run yourself. The [Agent Kit](agent-kit/) is the next step: onboarding an AI agent the way you'd onboard a new team member, with a Sprint Goal and Definition of Done, a Role Card, a Working Agreement, a 5-3-5 map of who it serves, and an [Autonomy Ladder](agent-kit/AUTONOMY-LADDER.md) where trust is earned sprint by sprint, on evidence.

## How the pieces fit

```mermaid
flowchart LR
    A[Jira / Linear / ADO export<br/>sanitised] --> B{Guardrail check<br/>no PII, no client names}
    B -->|green| C[Sprint Risk Detector]
    B -->|green| D[Backlog Refinement Assistant]
    E[Retro notes<br/>anonymised] --> B
    B -->|green| F[Retro Summary Assistant]
    C --> G[Scrum Master reviews<br/>and challenges output]
    D --> G
    F --> G
    G --> H[Human conversation<br/>with the team]
    H --> I[Decision + action owned by the team]
```

## Principles

1. **Human-in-the-loop, always.** AI output is a draft hypothesis, never a verdict about a person.
2. **No individual performance scoring.** Nothing here ranks team members. Metrics describe the system, not people.
3. **Sanitise first.** See the [guardrails](guardrails/responsible-ai-for-agile-teams.md). Use your organisation's approved AI tool.
4. **Show your working.** Every prompt asks the AI to cite which input led to each conclusion, so you can check it.
5. **The team owns the action.** AI can suggest; only the team commits.

## Quick start (15 minutes)

1. Read the [guardrails](guardrails/responsible-ai-for-agile-teams.md).
2. Export your current sprint (key, title, status, points, assignee role, days in status, blocked flag).
3. Replace names with roles (`Dev-1`, `QA-1`) and remove client identifiers.
4. Run the [Sprint Risk Detector prompt](sprint-risk-detector/README.md#the-prompt).
5. Pick the top two risks and take them to your next Daily Scrum *as questions, not announcements*.

## Repository structure

```
AI-for-Scrum-Masters/
├── README.md
├── guardrails/
│   └── responsible-ai-for-agile-teams.md
├── sprint-risk-detector/
│   ├── README.md              # method, signals, prompt, example output
│   └── sample-sprint-data.md  # synthetic data to practise with
├── retro-summary-assistant/
│   └── README.md
├── backlog-refinement-assistant/
│   └── README.md
├── prompt-library/
│   ├── README.md
│   ├── 01-sprint-planning.md
│   ├── 02-backlog-refinement.md
│   ├── 03-daily-scrum.md
│   ├── 04-retrospectives.md
│   ├── 05-stakeholder-communication.md
│   ├── 06-coaching-conversations.md
│   └── 07-team-conflict-resolution.md
├── agent-kit/
│   ├── README.md
│   ├── FRAMEWORK.md           # the Agent Onboarding Canvas and 5-3-5 health check
│   ├── AUTONOMY-LADDER.md     # Shadow → Draft → Co-pilot → Autopilot
│   ├── templates/
│   │   └── agent-charter.md
│   └── agents/
│       ├── sprint-scribe.md
│       ├── blocker-radar.md
│       ├── retro-listener.md
│       └── backlog-gardener.md
├── case-studies/
│   └── reducing-review-wait-with-ai.md
└── diagrams/
    └── ai-assisted-sprint-cycle.md
```

## Related repositories

- [Scrum-Master-Playbook](https://github.com/saikatsunilganguly-cpu/Scrum-Master-Playbook): the people side, including my 5-3-5 Relationship Framework
- [Ask My Playbook](https://github.com/saikatsunilganguly-cpu/ask-my-playbook): ask that playbook a question and get a cited answer ([try it live](https://ask-my-playbook.streamlit.app))
- [RoboDad-Delivery-Dashboard](https://github.com/saikatsunilganguly-cpu/RoboDad-Delivery-Dashboard): flow, velocity and forecasting on a real product's Jira board ([see it live](https://saikatsunilganguly-cpu.github.io/RoboDad-Delivery-Dashboard/))

## Licence

Content is shared under [CC BY 4.0](LICENSE). Use it, adapt it, credit it.

Built with AI assistance; I own the decisions and review.
