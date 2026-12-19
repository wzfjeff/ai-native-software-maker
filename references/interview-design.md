# Interview design & fake-requirement identification

Used in Stage 1 (requirements) and Stage 2 (current-process analysis). Goal: use a logical interview to help the user clarify real needs, drop fake ones, and adapt to different audiences.

## Methodology reference: international consulting firms' delivery methodology

The delivery methodology common among international consulting firms splits software delivery into six stages with a **Confirm gate at the end of every stage**; the requirements stage takes "the sponsor's goals and expectations" and the "business case that defines the value delivered" as key inputs, and uses a **Requirements Traceability Matrix (RTM)** to keep every requirement traceable to its real source.

This skill's interview design borrows three points:

1. **Staged + confirmation gates**: the interview runs in rounds; at the end of each round restate only what is new or changed and confirm, without re-pasting the whole list, and never skip a stage.
2. **Value-oriented (business case)**: ask "what value to achieve" before "what features to have."
3. **Traceable requirements (RTM)**: every requirement can say "who raised it, which scenario, what value."

It also borrows the **diverge → converge** rhythm of design-thinking workshops: diverge to hear pain points first, then converge to focus the requirements.

## Four-step interview funnel (diverge → converge)

Proceed in order; at the end of each step confirm only what is new or changed in this step, without re-pasting the whole list.

### Step 1: empathize with the current state (diverge · listen)
Goal: let the user tell, in their own words, "how it's done now / what they want to do."

- Open-ended questions; don't interrupt, correct, or throw jargon.
- Record the original wording, keep the user's language, don't rush to translate it into "requirements."
- Follow up: "Can you walk me through it?" "What exactly happened then?"

### Step 2: dig into pain points (diverge · ask)
Goal: dig surface asks down to the root cause.

- Use the 5 Whys to keep asking "why."
- Look for repetitive manual work, waiting, errors, information breaks.
- Ask "what's the most annoying / most time-consuming / most error-prone part."

### Step 3: clarify value (converge · distinguish)
Goal: identify fake needs and confirm real value.

- Translate pain points into "what outcome to achieve."
- Filter fake needs with the three identification tests (below).
- Produce a business-case draft of "problem → cost → goal → benefit."

### Step 4: confirm boundaries (converge · decide)
Goal: nail down the boundaries with a user-story map / prototype playback.

- Replay the requirements; confirm "what to do, what not to do."
- Clarify "what counts as done" (success criteria).
- Have the user prioritize (MoSCoW).

## Fake-requirement identification

### Five signals of a fake need

| Signal | How it shows |
|--------|--------------|
| Can't name the pain | "I want an X," but can't answer "what problem does it solve" |
| Zero cost | "What if you don't do it?" → "nothing much" |
| Vague scenario | Can't say "when did it last happen, and what happened" |
| Solution as need | The user gives a concrete technical solution, not the problem to solve |
| Following the crowd | "Everyone's doing it" rather than a real pain of their own |

### Three identification tests

1. **Cost test**: if not done, what do you lose? (can't name a cost = fake need)
2. **Scenario test**: when and where did it last happen? (can't tell a concrete scenario = fake need)
3. **Value test**: what do you save after solving it? (can't name a benefit = fake need)

### Handling after identification

- Passes all three tests → real need, into the requirement list.
- Partially doubtful → mark "to verify," verify with a small prototype step.
- Clearly fake → gently point it out, guide back to the real pain.

> Note: "solution as need" does not mean dropping the whole item. What the user says is an implementation claim, but there is usually a real business goal behind it — rewrite it per the next section instead of discarding it.

## Implementation claim → business semantics rewriting (required in Stage 1)

**Why**: the user is not a software professional and often states the "interface they imagine" as the requirement ("fill several times in a text box," "write it in the format `2026-12-12 14:00 16:00`," "add a dropdown"). These are **implementation claims**, not requirements; writing them into the requirement list as-is carries them into the TO-BE design and hard-codes the wrong control into the code. And because the user usually can't name the correct control, such claims are very likely wrong to begin with.

**How to tell**: any of the following counts as an implementation claim — a specific control name (text box / dropdown / popup / button / table), a prescribed writing format, an interface layout or step description, a specific technical product or solution name. This corresponds to the "solution as need" among the five fake-need signals, but the handling is rewriting, not dropping.

**Rewriting formula**: `who + in what scenario + what data to submit/obtain + what outcome to achieve`. Keep only the business semantics and the data; delete the entire "how to input" part.

| User's wording (implementation claim) | Rewritten requirement (business semantics) | Stripped item |
|---|---|---|
| "Teachers fill several available times in a text box" | When a teacher objects to a schedule, they can submit several available time ranges for the org to reschedule | Text box, space-separated handwritten format |
| "Fill the date in `YYYY-MM-DD HH:mm`" | The system needs the class date and start/end time | Handwritten format requirement |
| "Add a dropdown to pick the teacher" | Publishing a class requires specifying the teacher | Dropdown |

**Record**: each stripped item goes into the "implementation-claim stripping record" — original wording, source (interview round), reason, and the business-semantics requirement number it maps to. The purpose is not to negate the user, but to stay traceable, and so that in Stage 4 you can see which wording once misled the design. **Do not** write stripped items into the requirement list, and don't name controls when restating at the confirmation gate.

**Downstream**: Stage 2's AS-IS only describes current practice and doesn't inherit control claims; Stage 3's TO-BE and interaction-constraint list inherit business semantics, and if control wording remains upstream, rewrite it per this section; Stage 4 has the AI decide the control form by the user persona and the `ui-control-selection.md` decision table, and control names that appeared upstream are not a basis for selection; Stage 6 archives the stripping record together with the requirement list.

**Gate self-check**: no control names or format requirements can be found in the requirement list; every stripped item traces to its original wording; the restatement to the user is in business language.

## Audience-specific interview strategies

Different interviewees have different ways of expressing, levels of abstraction, and psychological thresholds; adjust the rhythm and questioning.

### Children (about 6–12)
Traits: direct expression, weak abstraction, short attention, easily led, influenced by parents.

- Use concrete objects, drawing, and stories to draw out needs; fewer big open questions.
- One thing at a time; give options to pick from.
- Observing behavior (how they play, how they use it) is more reliable than just listening.
- Parents supplement, but listen to the child's own words first.

Note: no technical words throughout; don't ask "what features do you want," ask "what do you want it to help you do."

### Teenagers (about 13–18)
Traits: expressive but seek individuality, may not say what they mean, care about peers' views.

- Talk as equals, respect their views, less lecturing.
- Use projection questions like "how would your classmate / friend use it."
- Give them choice and a sense of control; let them participate in design.

Note: distinguish "wanting to look cool" from "real need"; don't talk down to them.

### Non-technical adults
Traits: know the business but not the tech; tend to treat solutions as needs and "features" as "goals."

- Focus on business goals; ask about "results" more than "features."
- Have them walk through the current process, thinking aloud.
- Use everyday analogies to explain technical concepts.
- Distinguish "what they want" from "what they need."

Note: avoid jargon; push "I want an X system" into "what do you want to achieve with it."

### The elderly (about 60+)
Traits: rich experience but may be unfamiliar with new tech, slow to express, afraid of not learning / making mistakes.

- Slow pace, patient, one point at a time, confirm understanding repeatedly.
- Use everyday-scenario analogies, emphasize "simple, no learning."
- Respect their experience; don't make them feel they're being "taught."
- Care about the "are they willing to use it" psychological threshold, not just features.

Note: slow down, keep concepts concrete; ask "how do you do this now," not "what app do you want."

### Choosing the audience

- First ask "who is the end user," not "who am I talking to."
- The users may be a mix (e.g. "parent + child"), requiring separate or layered interviews.

### Technical-background tier (decides the UAT criteria, not just wording)

The persona must separately record technical background, because it decides how acceptance works and how deep defect communication goes:

| Tier | How to tell | UAT focus | Wording requirement |
|---|---|---|---|
| Technical | Software / IT, can read logs and errors | Functional pass + **root cause, impact, regression evidence for repeat defects** | Jargon OK, give the "symptom → root cause → fix → verify" chain |
| Non-technical | The elderly, children, front-line business staff, the owner themselves | Every control **is clickable and responds**, the main flow completes | No jargon; don't explain local-static / cloud hosting / preview channel |

- When unsure, treat as **non-technical**.
- With multiple user types in one project, run both checklists separately — not just one, and don't hold non-technical users to the technical criteria.
- For technical users: give the root cause when a similar defect appears a second time, don't just say "fixed."
- For non-technical users: **never trade a technical boundary for a passing acceptance** (e.g. "this is a static-version limitation" is not a reason for "unclickable still passes").

## General interview principles

1. Listen first, ask later; restate only what is new or changed in this round; don't rush to give solutions.
2. Use the user's own language; don't introduce jargon.
3. Focus on one topic at a time; avoid jumping around.
4. Record the original wording and your understanding separately.
5. At the end of each round restate the changes and confirm; continue only after "yes." Do not re-paste the whole list.

## Interview output → handoff to the next stage

When the interview ends, produce:

- User persona (technical-background tier, age group, device, usage frequency, whether IT support exists)
- Requirement list (each marked: source, scenario, value, priority)
- Fake-requirement drop record (what was rejected and why)
- Implementation-claim stripping record (original wording, reason, mapped requirement number)
- AS-IS current process (to set up Stage 2)

Then move to Stage 2's process-detail confirmation in SKILL.md.
