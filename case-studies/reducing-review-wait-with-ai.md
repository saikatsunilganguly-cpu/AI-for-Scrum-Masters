# Case Study: Halving code-review wait time through AI adoption

**Context:** backend billing team, eCommerce/hosting platform · **My role:** Engineering Manager / Scrum Master · **Data:** team-level, anonymised

## The problem

The team's lead time for a change was around **10 days**. When we broke it down by stage, about **half of that was waiting in the code-review queue.** It wasn't time spent reviewing. It was time spent *waiting* for review.

The root cause was structural: **one senior reviewer** covered several teams. Everyone was busy, and the system was blocked.

```mermaid
flowchart LR
    A[Dev: ~2–3 days] --> B[Waiting for review: ~5 days]
    B --> C[Review + fixes: ~1 day]
    C --> D[Test + release: ~1–2 days]
    style B fill:#f8d7da,stroke:#c00
```

## What I did

1. **Made the wait visible.** Lead time split by stage, shown at Sprint Review. Once people saw that half the time was waiting, the conversation moved from "work harder" to "fix the queue".
2. **Built the case for AI assistance.** I proposed AI tools (Claude) to help with first-pass review: catching obvious issues, explaining unfamiliar code and drafting tests. That way the senior reviewer could focus on design and risk.
3. **Got licences approved.** I worked through procurement and security approval for team Claude licences.
4. **Made upskilling part of growth, not extra work.** AI-skill development became part of bi-weekly performance conversations, so learning time was legitimate rather than squeezed in.
5. **Kept humans accountable.** AI assisted. A human still approved every merge.

## Outcome

- **Review-queue wait time cut roughly in half**, which brought down overall lead time.
- The senior reviewer's time moved toward higher-value design and risk review.
- The team built a shared, practical understanding of where AI helps and where it doesn't.

## Lessons

- **Measure the wait, not the work.** Most delay lives in queues.
- **AI adoption is a change-management problem**, not a tooling problem: licences, policy, time to learn and psychological safety to experiment.
- **Tie learning to growth conversations**, or it never happens.

## Interview talking point

> "Our lead time was about ten days, and half of it was code waiting for one overloaded reviewer. I made the queue visible, got AI licences approved, and built AI upskilling into our bi-weekly growth conversations. The review wait dropped by about half. And the senior reviewer spent his time on design and risk instead of typos."
