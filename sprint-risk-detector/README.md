# Sprint Risk Detector

**Goal:** surface sprint risks by day 3–4 of a two-week sprint, while there is still time to act.

## The signals I look for

AI is only as good as the signals you give it. These are the ones that have predicted trouble in my teams:

| Signal | Why it matters | Rule of thumb |
|---|---|---|
| **Ageing work in progress** | Items stuck longer than usual rarely finish on time | In status > 1.5× the team's median cycle time for that stage |
| **WIP above limit** | Context switching kills flow | Active items > team size |
| **Review / QA queue growth** | Hidden bottleneck; the work is "done" but not done | Waiting items increasing 2 days running |
| **Unstarted big items** | Large stories started late almost always spill | ≥ 5 points not started by day 4 |
| **Scope added mid-sprint** | Erodes the Sprint Goal | > 10% of committed points added |
| **Blocked with no owner** | Nobody is unblocking it | Blocked flag + no action in 24h |
| **Single-person dependency** | Bus factor of one | > 40% of remaining work needs one role |
| **Sprint Goal drift** | Busy, but on the wrong things | < 50% of active items linked to the Sprint Goal |

## How it works

```mermaid
sequenceDiagram
    participant SM as Scrum Master
    participant T as Jira/Linear export
    participant AI as Approved AI tool
    participant Team
    SM->>T: Export sprint (day 3–4)
    SM->>SM: Sanitise: roles not names
    SM->>AI: Data + Sprint Goal + prompt
    AI-->>SM: Risk list with evidence + confidence
    SM->>SM: Verify each risk against the board
    SM->>Team: Raise top 2 as questions at Daily Scrum
    Team-->>SM: Team decides: swarm, descope, escalate
```

## The prompt

```text
You are an experienced Scrum Master reviewing a sprint at day {DAY} of {LENGTH}.

Sprint Goal: "{SPRINT_GOAL}"
Team size: {N} people. Median cycle time: {X} days. WIP limit: {W}.

Sprint data (CSV) follows. People are anonymised as roles.
{PASTE DATA}

Tasks:
1. Identify the top 5 risks to the Sprint Goal (not to velocity).
2. For each risk give: the signal, the evidence (cite item keys), likelihood (High/Med/Low),
   impact on the Sprint Goal, and ONE question the Scrum Master could ask the team.
3. Flag any item you cannot assess because data is missing.
4. Do NOT comment on individual performance. Describe the system, not the people.
5. End with: "What I would want to verify before acting:" and list 3 checks.

Format as a table, then the checks.
```

The `{...}` values come from your own sprint; the [sample data](sample-sprint-data.md) shows a complete, filled-in example.

## Example output (from the sample data)

| # | Risk | Evidence | Likelihood | Question for the team |
|---|---|---|---|---|
| 1 | Code-review queue is the bottleneck | PAY-212, PAY-215, PAY-219 all "In Review" 3+ days; one reviewer role | High | "What would it take for us to review each other's PRs today?" |
| 2 | Largest goal-critical story not started | PAY-220 (8 pts) "To Do" on day 4 | High | "Is PAY-220 still the right size, or can we slice it?" |
| 3 | Mid-sprint scope added | PAY-224, PAY-225 added day 2 (+6 pts, 15%) | Med | "What did we agree to drop when these came in?" |
| 4 | Blocked item without owner | PAY-217 blocked on vendor API since day 2 | Med | "Who's chasing the vendor, and when do we escalate?" |
| 5 | QA dependency on one role | 5 of 7 remaining items need QA-1 | Med | "How can devs help with testing this sprint?" |

## What I do with it

- **Never paste the table into Slack.** It reads as blame. Use the questions.
- Raise **at most two** risks at the Daily Scrum. More than that is noise.
- If a risk threatens the Sprint Goal, talk to the Product Owner **the same day**.
- Re-run at day 7. Compare. Did our actions work?
