# AI-native process optimization principles

Used in Stage 3: redesign the AS-IS process into a TO-BE process that fits AI-native characteristics.

## What "AI-native" means

AI-native is not "stuffing an AI step into an old process," but treating AI as a first-class participant in the process from the start: it can read structured input, produce output consumable by both machines and humans, and keep improving from feedback.

The test: if you replaced a human with an always-online AI, would the process still run — and run better?

## Design principles

1. **Structured data interfaces before human interfaces**
   Let data flow between steps in structured form (JSON, tables, APIs) instead of having people click around and copy-paste.

2. **Natural language is the interface**
   Where a sentence or a paragraph can drive the process, don't ask the user to fill complex forms. The more natural the input, the more the AI can deliver.

3. **End-to-end automation, fewer manual handoffs**
   Adjacent steps that can connect automatically shouldn't keep a human. Every "a human passes A's result to B" is a break waiting to be removed.

   > Boundary note: this principle describes the **TO-BE business flow of the software being delivered**, not this skill's six-stage workflow itself. This skill's interviews, per-stage confirmation gates, UAT, and final acceptance still need real people; only the coding and test execution in stages 4–5 are automated by the AI agent.

4. **Judgment to the AI, key decisions to humans**
   Repetitive, rule-clear judgments (classification, extraction, comparison, draft generation) go to the AI; high-impact, accountable decisions keep human confirmation.

5. **Observable and feedback-driven**
   Every AI step's input and output is traceable, and the user can give feedback (good/bad/correct), so later runs keep improving.

6. **Tolerate fuzzy input, produce definite output**
   The AI can handle spelling, synonyms, and incomplete input, but the final output should be structured and verifiable.

7. **Fail by degrading**
   Design a fallback path for AI failure (fall back to human, show a hint) instead of the whole process freezing.

## Anti-patterns (fake AI-native)

| Anti-pattern | Problem |
|--------------|---------|
| Treating AI as a "nice-to-have" last step | The process isn't rebuilt; the old inefficient steps stay as-is |
| Making humans do repetitive judgments the AI is better at | The judgment could be automated but stays manual |
| Making the AI do accountable key decisions with no human review | No one catches it when it goes wrong |
| Output as unparseable long text | Downstream can't consume it directly; humans still have to rework it |
| Data only passing between people by word-of-mouth / screenshots | The AI can't get in; the process can't be automated |

## Human-AI division judgment framework

Ask of every step: is this "repeatable labor with enumerable rules" or "a decision requiring judgment and accountability"?

| Trait | To AI | Keep human |
|-------|-------|------------|
| Clear rules, repeatable | ✅ | |
| Heavy data processing / extraction / classification | ✅ | |
| Draft generation, translation, summarization | ✅ | |
| Compliance / safety / financial accountability | | ✅ review |
| High-impact and irreversible | | ✅ decide |
| Subjective taste / relationship maintenance | | ✅ |

## TO-BE output template

```
## Old vs new process comparison
| Step | AS-IS | TO-BE | Change |
|------|-------|-------|--------|
| 1    | manual ... | AI ... | automated |
| 2    | ... | ... | keep human |

## Human-AI division table
| Step | Who | Note |
|------|-----|------|
| ...  | AI  | ...  |
| ...  | Human review | ... |

## Data flow
Input source → AI processing → output destination → feedback loop
```

**Gate**: only code after the user confirms the TO-BE process. For steps the user worries about being AI-ized, keep them human and explain why.
