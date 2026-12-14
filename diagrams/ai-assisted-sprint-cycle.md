# AI-Assisted Sprint Cycle

Where AI supports the Scrum Master in each Scrum event, and where it deliberately does not.

```mermaid
flowchart TB
    subgraph Refinement
      R1[AI pre-checks stories: INVEST, AC, slicing] --> R2[Team discusses and decides Ready]
    end
    subgraph Planning
      P1[AI drafts Sprint Goal options + capacity check] --> P2[Team commits]
    end
    subgraph Sprint
      S1[Day 3–4: Sprint Risk Detector] --> S2[Daily Scrum: 2 questions, not a report]
      S3[Day 7: re-run, compare] --> S2
    end
    subgraph Review
      V1[AI drafts stakeholder summary from flow data] --> V2[SM edits, PO presents]
    end
    subgraph Retro
      T1[AI clusters notes + cross-sprint patterns] --> T2[Team chooses experiments]
    end
    Refinement --> Planning --> Sprint --> Review --> Retro --> Refinement
```

| Event | AI helps with | AI never does |
|---|---|---|
| Refinement | Quality checks, slicing ideas | Estimate, decide Ready |
| Planning | Goal options, capacity maths, pre-mortem | Commit on the team's behalf |
| Daily Scrum | Ageing-work and risk signals | Run the meeting, assign work |
| Review | Draft summaries | Present to stakeholders |
| Retro | Clustering, pattern-spotting | Decide actions, de-anonymise notes |
