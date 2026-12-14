# Retro Summary Assistant

**Goal:** turn messy retrospective notes into themes, recurring patterns and a short follow-up list, so the next retro starts from evidence instead of memory.

## Where it helps most

1. **Single retro:** cluster 40 sticky notes into 5 themes in a minute, so you spend the session on discussion instead of grouping.
2. **Across sprints:** "We've raised environment instability in 4 of the last 6 retros." That's a pattern humans miss.
3. **Action follow-through:** which actions were completed, which quietly died.

## Flow

```mermaid
flowchart LR
    A[Retro board export<br/>Miro / Confluence / FigJam] --> B[Anonymise]
    B --> C[AI: cluster + sentiment + recurring themes]
    C --> D[SM verifies against the board]
    D --> E[Next retro opens with:<br/>'Here's what we said last 3 sprints']
    E --> F[Team chooses 1–2 actions<br/>owner + date]
    F --> G[Action log]
    G --> C
```

## Prompt 1: Single retro clustering

```text
Below are anonymised notes from a sprint retrospective (format: {FORMAT}).
Group them into 4–6 themes. For each theme give:
- a neutral theme name (no blame language)
- the notes that belong to it (quote them exactly)
- the overall tone (positive / mixed / concern)
Then list notes that don't fit any theme. Do not invent notes. Do not suggest actions yet.
{NOTES}
```

## Prompt 2: Pattern across sprints

```text
Here are retrospective theme summaries and action logs from the last {N} sprints.
1. Which themes recur in 3 or more sprints? Show which sprints.
2. Which actions were completed, which were dropped, which have no evidence either way?
3. Where did a theme disappear after an action? (possible evidence the action worked)
4. Suggest 3 questions the Scrum Master could open the next retro with.
Do not attribute anything to individuals.
{SUMMARIES}
```

## Prompt 3: Psychological-safety read (handle with care)

```text
Look at the language in these anonymised retro notes. Without guessing who wrote what:
- Is feedback mostly about process, or are there signs of blame or fear (e.g. "someone always…")?
- Are there topics that seem conspicuously absent given the sprint events listed?
Give observations as tentative hypotheses for the Scrum Master to explore, not conclusions.
```

> ⚠️ Never use Prompt 3 to work out who wrote a note. Anonymity is what makes honest retros possible.

## Example: what the next retro opens with

> "Over the last three sprints, 'waiting for code review' came up every time. Two sprints ago we agreed to pair-review on Tuesdays. Since then it came up once, not three times. Do we keep it, change it, or drop it?"

That's the point: evidence-based continuity, owned by the team.
