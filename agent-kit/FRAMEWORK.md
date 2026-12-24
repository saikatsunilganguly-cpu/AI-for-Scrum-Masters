# The Agent Onboarding Canvas

Six parts that take an agent from "wouldn't it be nice if AI did this" to something you can actually trust.

```
 ┌─────────────────────────────────────────────────────────────┐
 │  0. THE THREE-SPRINT TEST  →  should this be an agent?      │
 ├─────────────────────────────────────────────────────────────┤
 │  1. SPRINT GOAL         what outcome, and what "done" means │
 │  2. ROLE CARD           who it is and its lane              │
 │  3. WORKING AGREEMENT   how it behaves and when it escalates│
 │  4. TEAM CONTEXT        who it serves (the 5-3-5 map)       │
 │  5. PLAYBOOK            inputs, steps, tools, output        │
 │  6. AUTONOMY LADDER     how much it's trusted to do alone   │
 └─────────────────────────────────────────────────────────────┘
```

---

## 0. The Three-Sprint Test

Before building anything, ask three questions about the task:

1. **Does it happen every sprint?** If you'll only do it a couple of times, a chat prompt is enough.
2. **Does it come out roughly the same way every time?** Same kind of input, same shape of output. If it needs fresh judgement every time, keep it human.
3. **Would you rather spend that time with people?** This is the one that matters most. The point isn't efficiency for its own sake. It's getting the Scrum Master back into the room with the team.

**Three yeses: build an agent. Anything less: don't.** Keep doing it yourself or use a simple prompt. An agent that costs more effort to look after than the task it replaced is just one more thing to manage.

---

## 1. Sprint Goal

Give the agent an outcome, not a task list. Then write the **Definition of Done**, the same way you would for a story.

- Start with **why** this matters, so the agent can make sensible calls when something unexpected comes up.
- Keep the goal to **one sentence**. If you can't, the agent isn't ready to be built yet.
- Make the Definition of Done **observable**. Someone else should be able to look at the output and say yes or no.

> ❌ "Help with sprint reporting."
> ✅ "Stakeholders understand what the team delivered and what's at risk without needing a meeting. **Done means:** by 10 a.m. the day after sprint review, a one-page report is drafted with every number traceable to the tool, risks named plainly, and nothing sent without my approval."

**Pro move:** after you write the goal, ask the AI to *interview you* before it starts. "Before you draft anything, ask me whatever you need to know to hit this Definition of Done." The questions it asks will show you what you left out.

---

## 2. Role Card

Who is this agent, and where does its job stop?

- **Name.** Give it one. It sounds silly, but it makes the agent easier to talk about with your team ("Has Blocker Radar run yet?").
- **Role:** one line.
- **Lane:** what it's responsible for.
- **Never-touch list:** what it must not do, even if it could. This is the most important part of the card.

Think of the never-touch list as the agent's guardrails. Write it before you give the agent any access to your tools.

---

## 3. Working Agreement

Your team has a working agreement. Your agent should have one too. It covers *how* the agent behaves:

- **Tone:** how it writes and talks.
- **Values:** what it cares about. For example: transparency over polish, facts over spin.
- **When unsure:** what it does when it isn't sure. The default in this kit is always **flag it, don't guess.**
- **Escalation:** who it brings things to, and how fast.
- **Never say:** phrases or habits you don't want, like corporate filler or blaming individuals.

**Tip:** don't write the working agreement from scratch. Give the AI examples of your own writing (past sprint reports, Slack updates, emails) and ask it to describe your voice. Edit what it gives you, then use that.

---

## 4. Team Context: the 5-3-5 Map

A new team member needs to know who they're working for. So does an agent. Use the team-level version of **5-3-5** (the [one-to-one version](https://github.com/saikatsunilganguly-cpu/Scrum-Master-Playbook/blob/main/frameworks/5-3-5-relationship-framework.md) is a cap on how much I talk):

| | Who | What the agent needs to know |
|---|---|---|
| **First 5: The Team** | The people doing the work | Names and roles, how they like to communicate, what's sensitive, what they find helpful versus intrusive |
| **3: Leadership & Alignment** | You, your manager, product leadership | Priorities, goals or OKRs, what's in scope, what needs approval |
| **Last 5: Stakeholders & Customers** | The people the work is for | Who reads the output, what they care about, how much detail they want |

### The 5-3-5 health check

Before an agent goes live, and again at every promotion, run it through these three questions:

- **First 5:** Does this agent give time back to the team, or does it create more noise and more pings? If the team feels watched instead of helped, stop.
- **3:** Does it stay inside the guardrails leadership agreed to? Can I explain what it does in one sentence to my manager?
- **Last 5:** Are stakeholders getting something better (clearer, faster, more honest) than before?

If an agent fails the First 5 check, nothing else matters. **People before process applies to agents too.**

---

## 5. Playbook

The step-by-step:

- **Inputs:** where its information comes from (Jira, Linear, Azure DevOps, Confluence, Slack, retro boards).
- **Steps:** what it does, in order.
- **Tools and access:** what it's connected to. Start read-only wherever you can.
- **Output:** the exact format, ideally with an example.

**The fastest way to write a playbook:** you've probably already done this task dozens of times. Give the AI your last five or six versions (past sprint reports, past retro summaries) and ask it to work out the pattern and write the steps. Then edit the result. It's much quicker than writing it all from memory.

---

## 6. Autonomy Ladder

How much the agent is trusted to do on its own. Every agent starts at Rung 1 and earns its way up with evidence. See [`AUTONOMY-LADDER.md`](AUTONOMY-LADDER.md).

---

## Principle: One Agent, One Lane

Build several small agents, not one agent that does everything.

An agent asked to do too many jobs gets confused the same way a person does: priorities blur, quality drops, and mistakes get harder to trace. Each agent in this kit does **one** thing.

When you have several, you can add a **coordinator**: a single agent you talk to, which hands work to the specialists and pulls their outputs together. It's the same idea as a Scrum Master serving several teams. The coordinator doesn't do the work. It keeps the work flowing.

```
              You
               │
        ┌──────┴──────┐
        │ Coordinator │   ← you talk to one agent
        └──────┬──────┘
   ┌───────┬───┴────┬──────────┐
 Sprint  Blocker  Retro    Backlog
 Scribe   Radar  Listener  Gardener
```

## Principle: Right-size the model

Most AI platforms offer a fast, cheaper model and a more powerful, more expensive one. Use the powerful model to **design and test** the agent. Once its playbook is settled, run it day to day on the lighter model. A well-defined, repetitive job rarely needs the most powerful model.
