# Questioning toolkit & output templates

Used in Stage 1, alongside `interview-design.md` (interview methodology and fake-requirement identification). This file provides concrete questioning tools and record templates.

> Division of labor: `interview-design.md` covers "how to talk" (interview funnel, audience strategies, fake-requirement identification); this file covers "what to ask with and how to record" (questioning frameworks + output templates).

## 5W1H questioning framework

| Dimension | What to clarify |
|-----------|-----------------|
| Who | Who uses it? Who benefits? Who is the final decision maker? |
| What | What exactly to do? What is the input and the expected output? |
| When | How often? Any timeliness requirement? |
| Where | In what scenario/environment does it happen? |
| Why | Why now? What is the cost of not doing it? |
| How | How is it done now? How is it expected to be done? |

## User story template

Describe each requirement in one sentence as "role + goal + benefit":

```
As a [role], I want to [do something] so that [I get some benefit].
```

Example: As a store manager, I want to auto-summarize each store's sales data every day, so that I can skip manual reconciliation and see the business in time.

## Pain point — scenario — benefit

Ask three layers for every requirement, working with the "three identification tests" in `interview-design.md`:

1. Pain point: what is most annoying / time-consuming / error-prone right now?
2. Scenario: at what exact moment and step does this pain happen?
3. Benefit: what do you expect to save after solving it (time / money / error rate)?

## Key follow-up techniques

- "What outcome do you ultimately want?" — push "wanted features" into "wanted results."
- "If you could only do one thing, which would you solve first?" — force out the priority.
- "How do you do this manually today? Walk me through it." — surface the current state and set up Stage 2.
- "What counts as special / exceptional?" — surface boundaries and edge cases.

## Business case template (borrowed from international consulting firms' delivery methodology)

Use "problem → cost → goal → benefit" to verify there is real value behind each requirement — the core tool for identifying fake needs:

```
| Element | Content |
|---------|---------|
| Problem | What concrete problem exists now |
| Cost    | What you lose if unsolved (time / money / error rate) |
| Goal    | What outcome to achieve |
| Benefit | What you get after solving (measurable) |
```

If neither "cost" nor "benefit" can be filled in → very likely a fake need; go back to the identification tests in `interview-design.md` to re-confirm.

## Requirements Traceability Matrix (RTM)

Keeps every requirement traceable: who raised it, which scenario, what value. Prevents requirements from appearing out of nowhere or drifting midway.

```
| ID  | Requirement description | Source | Source scenario | Business value | Priority |
|-----|-------------------------|--------|-----------------|----------------|----------|
| R1  | As a ...                | Manager| Daily reconcile | Save 2 hours   | Must     |
```

## Requirement priority (MoSCoW)

| Level | Meaning | Handling |
|-------|---------|----------|
| Must | Without it, it's not this software | Required in v1 |
| Should | Important but can be deferred | Do early, can defer |
| Could | Nice to have | Do when time allows |
| Won't | Explicitly excluded this round | Record in the "won't do" list |

## Requirements Confirmation Sheet template (Stage 1 output, written only once)

```
## Requirement list
- Target users (who the end user is; note it may be multiple audiences):
- Core scenarios:
- Requirement items:
  | ID  | Description (user story) | Source | Source scenario | Business value | Priority |
  |-----|--------------------------|--------|-----------------|----------------|----------|
  | R1  | As a ... I want ... so that ... | ... | ... | ... | Must   |
- Success criteria (what counts as done):
  | ID  | Acceptance criterion | Measurable indicator |
  |-----|----------------------|----------------------|
  | A1  | ...                  | ...                  |
- Fake-requirement drop record:
  | Rejected need | Reason | Identification test |
  |---------------|--------|---------------------|
- Won't do this round:
```

**Gate**: the sheet above is the Stage 1 output — write it once, present it as-is, and enter Stage 2 only after "yes, exactly that." **Never write a second restatement.**
