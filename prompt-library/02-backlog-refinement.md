# Backlog Refinement Prompts

### 1. INVEST check
```text
Assess each story against INVEST. One line per letter. Mark "needs work" with a specific fix. {STORIES}
```
### 2. Acceptance criteria generator
```text
Write Given/When/Then acceptance criteria for: {STORY}. Include 2 happy paths, 2 unhappy paths,
and 1 non-functional criterion (security, audit, performance or accessibility).
```
### 3. Vertical slicing
```text
Split {STORY} into slices that each deliver user value and can ship independently.
Use and name a slicing pattern (workflow steps, rules, data, interface, happy path first).
```
### 4. Find the hidden questions
```text
Read this story as a developer, a tester and a compliance reviewer in turn: {STORY}.
List the questions each would ask before they could start.
```
### 5. Regulatory flag (financial services)
```text
Does this story touch: customer personal data, consent, payments, audit logging, retention,
or regulatory reporting? {STORY}. For each "yes", suggest the acceptance criterion or Definition of Done item needed.
```
### 6. Backlog health review
```text
Here are the top {N} backlog items with age and last-updated date: {LIST}.
Identify items older than 90 days, duplicates, items without clear value, and items that look like solutions
rather than problems. Suggest what to discuss with the Product Owner.
```
### 7. Turn a request into a problem statement
```text
A stakeholder asked for: "{REQUEST}". Rewrite it as a problem statement (who, what pain, evidence, desired outcome)
and list 3 alternative solutions, one of which is "do nothing".
```
### 8. Definition of Ready draft
```text
Draft a lightweight Definition of Ready for a team working on {DOMAIN}. Max 7 items.
Explain which items are "must" and which are "conversation prompts" so it doesn't become a gate.
```
### 9. Refinement session agenda
```text
We have 60 minutes and {N} stories to refine, {M} of them big. Design an agenda that keeps energy up
and stops one story eating the whole session.
```
### 10. Estimation disagreement
```text
In refinement the team estimated {STORY} anywhere from {LOW} to {HIGH}. List the most likely
reasons for the spread and the questions that would surface the hidden assumption.
```
