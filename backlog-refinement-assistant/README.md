# Backlog Refinement Assistant

**Goal:** stories arrive at refinement already checked for clarity, size and testability, so the session goes on real questions instead of rewriting.

## Refinement quality checklist (what the AI checks against)

| Check | Pass looks like |
|---|---|
| **User value** | Clear "who" and "why", not just "what" |
| **INVEST** | Independent, Negotiable, Valuable, Estimable, Small, Testable |
| **Acceptance criteria** | Given/When/Then, including at least one unhappy path |
| **Dependencies** | Named, with an owner |
| **Non-functional** | Security, audit, accessibility and performance considered where relevant |
| **Regulatory flag** | In banking: does this touch customer data, consent, audit or reporting? |
| **Slice-ability** | > 8 points? Suggest vertical slices |

## Flow

```mermaid
flowchart TD
    A[PO drafts stories] --> B[AI pre-check 48h before refinement]
    B --> C[Quality report per story]
    C --> D[PO updates the obvious gaps]
    D --> E[Refinement session:<br/>team focuses on the real questions]
    E --> F[Ready / Not ready decision by the team]
```

## Prompt: Pre-refinement check

```text
Act as a Scrum Master preparing for backlog refinement.
Product context: {ONE PARAGRAPH}
For each story below:
1. Score it against INVEST (pass / needs work, one line why).
2. Rewrite weak acceptance criteria as Given/When/Then, including one unhappy path.
3. List open questions the team will probably ask.
4. If larger than ~5 days of work, propose 2–3 vertical slices that each deliver user value.
5. Flag anything touching customer data, payments, consent or audit logging.
Do not estimate story points; estimation belongs to the team.
{STORIES}
```

## Prompt: Slice a big story

```text
This story is too big for one sprint: {STORY}
Suggest vertical slices using these patterns: workflow steps, business-rule variations,
happy path first, data types, interface (UI vs API), performance later.
Each slice must be shippable and testable on its own. Show which pattern you used.
```

## Before / after example

**Before:** *"As a user I want to update payment details."*

**After (AI draft, PO-edited):**
> **As a** subscription customer whose card is expiring, **I want** to replace my default card in self-service, **so that** my renewal doesn't fail and I don't need to call support.
>
> - **Given** I'm signed in and have an active subscription, **when** I add a valid new card and set it as default, **then** all active subscriptions use it from the next renewal.
> - **Given** the new card is declined at verification, **when** I submit, **then** I see a plain-language error and my existing card stays default.
> - **Given** any change to the default method, **then** an audit entry records who, what and when (no full card number).
>
> **Suggested slices:** (1) add + set default for a single subscription; (2) apply to all subscriptions; (3) decline handling and messaging.

## Guardrail

AI never decides what is "Ready". The team does. The AI's job is to make the conversation shorter and better.
