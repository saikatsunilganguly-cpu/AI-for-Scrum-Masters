# Responsible AI for Agile Teams

Written for Scrum Masters working in **regulated environments** (banking, retirement & wealth, insurance, public sector). If your organisation has an AI policy, it wins over this page.

## The traffic-light rule

| 🟢 Green: OK in an approved AI tool | 🟡 Amber: only in an enterprise tool with data agreements | 🔴 Red: never |
|---|---|---|
| Story titles with client names removed | Internal architecture descriptions | Customer names, account numbers, balances |
| Status, points, days-in-status | Non-public roadmap items | Personal data (PII) of customers or staff |
| Role labels (`Dev-1`, `QA-2`) | Vendor contract terms | Credentials, keys, connection strings |
| Anonymised retro themes | Incident details without customer data | Individual performance notes or HR matters |
| Generic process questions | Unreleased financial figures | Anything under NDA you haven't cleared |

## Five rules I follow

1. **Use the approved tool.** If the company provides an enterprise AI licence, use it. Personal accounts are for public content only.
2. **Roles, not names.** Replace people with roles before anything leaves your machine. This also stops AI from "judging" individuals.
3. **Never score people.** No prompt in this repository asks AI to rate a team member's performance. If you find yourself writing one, stop.
4. **Verify before you speak.** Every AI claim gets checked against the source data before it reaches the team or a stakeholder.
5. **Be transparent.** Tell the team when you've used AI to prepare. Trust erodes fast if they find out later.

## Human-in-the-loop checkpoints

```mermaid
flowchart TD
    A[Raw data] --> B[Sanitise: roles not names, strip client IDs]
    B --> C[AI analysis]
    C --> D{Scrum Master check:<br/>Is every claim traceable to the data?}
    D -->|No| C
    D -->|Yes| E{Does this affect a person?}
    E -->|Yes| F[Private 1:1 conversation first, no AI output shared]
    E -->|No| G[Share as a question with the team]
    G --> H[Team decides]
```

## Audit trail (lightweight)

For anything that influences a delivery decision or a stakeholder report, keep a short note:

- Date, tool used, what data went in (category, not content)
- What the AI suggested
- What you checked and what you changed
- The decision the team made

In a bank, this habit is the difference between "the Scrum Master uses AI" and "the Scrum Master uses AI responsibly". Risk and compliance stakeholders notice the difference.
