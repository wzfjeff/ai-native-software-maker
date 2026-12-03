# Control-selection guide for non-technical users

Used in Stage 1 (record the user persona), Stage 3 (turn it into interaction constraints), Stage 4 (choose controls and implement pages), Stage 5 (system-test walkthrough), and Stage 6 (write the usage guide).

## Why this guide exists

The requester and the end user are usually not software professionals: they can't name things like "date picker" or "combination control," they can't judge which interaction is better, and they can often only say afterwards "this part is awkward." So controls and interaction forms are the AI's professional responsibility and must be chosen right in the first version, not fixed after the user names the right control. The skill's existing audience-specific interview strategy (`interview-design.md`) only covers "how to ask"; this guide fills in "how to implement." Paired with it is Stage 1's **business-semantics rewriting**: control names in the user's words are implementation claims and must be stripped first, never used as a basis for choosing controls (see `interview-design.md`).

**Default assumption**: until the user says otherwise, always design and choose controls for "non-technical, first-time use, no training, possibly elderly users."

**Boundary with business decisions**: control form, combination solutions, defaults, validation timing, error-message wording, font size and tap area, and step breakdown are decided by the AI; business rules, value ranges, and who may do what still need user confirmation. When unsure, offer 2–3 options described in plain language for easy comparison and let the user pick — don't ask "which control do you want," and don't expect the user to name a control.

## Control-selection decision table

| Data to input | Preferred control | Combination / note | Forbidden |
|---------------|-------------------|--------------------|-----------|
| Date | Date picker | Limit the selectable range; default in a sensible value | Text box requiring `YYYY-MM-DD` |
| Time | Time picker | Separate controls when paired with a date | Text box requiring `HH:mm` |
| Date + time | Date picker + time picker (combination) | WeChat mini program: `picker mode="date"` + `picker mode="time"`; Web: `<input type="date">` + `<input type="time">` | A single text box making the user hand-type the whole string in a fixed format |
| Enum (status, type, role) | Radio / dropdown / picker | Options in business language, not internal codes | Making the user type the enum value |
| Yes / no | Toggle switch | See the current state at a glance | Making the user type "yes"/"no" |
| Quantity | Number input / stepper | Set min/max, add the unit | Unbounded text input |
| Multiple records of the same structure | Add/remove repeating item group, each item still using structured controls | Default in one item, explicit limit, deletable | One multi-line text box making the user write line by line |
| People / files / images | Selection list, native file / album picker | Reuse existing data, don't re-enter | Making the user type a path or number |
| Free text (notes, comments) | Multi-line text box | **Only when the content genuinely can't be structured** | Stuffing structurable data into a text box |
| Finding in a long list | Search + filter + sort | Provide a calendar / grouped view | Making the user scan the whole table for one row |

**Platform differences**: confirm the target platform first (mini program / Web / desktop / CLI), then check that platform's native controls; don't hard-apply one platform's writing to another. When the platform has no single date-time control, use a combination, not a text box.

## Runtime-channel capability check (Stage 4 pre-gate)

**The rule**: whether a control is usable depends on whether the **runtime channel the user actually uses** implements its interaction — not on whether the platform docs list the control. "The native platform has this control" and "the channel on the user's side can click it" are two different things.

**Check table (produce before coding, write to disk with the code)**:

| Control / component | Target channel | Supports interaction? | Basis | Alternative |
|---------------------|----------------|------------------------|-------|-------------|
| Date / time picker | In-app preview (H5 transpile) | No | The transpiler gives picker a hard-coded "no H5 interaction support" notice | Build an option panel from basic components |
| List / button / mask | In-app preview (H5 transpile) | Yes | Clicked through and verified in that channel | — |
| Same as above | WeChat DevTools / real device | Yes | Native runtime | — |

**When the channel doesn't support it**: prefer building it from basic components (`view` + `bindtap` + `wx:for` + selected-state styling), not swapping among sibling control forms (date → time → selector). Changing form doesn't change channel capability; it only drags the same symptom into a second and third rework.

**Where the check basis comes from**: the channel's renderer / transpiler implementation (the per-component handling branch and degradation notice in its source), official capability notes, and one actual click-through in that channel. When they conflict, the click-through wins.

**Click-through discipline**: before delivery, click through each control in the target channel — open → select → display immediately → save → echo on edit. **All-green static assertions and all-green pure-logic cases do not equal interactive.**

**When it can't be verified**: state "this channel is unverifiable; verify in channel X"; never assume it works.

## Anti-pattern list (any occurrence counts as a defect)

1. Making the user hand-type structured data (dates, times, numbers, enums, multiple records) in a text box in a fixed format, with parsing code on the program side. **The root cause of this rework.**
2. Using placeholder text as documentation, hiding format requirements in gray hint text.
3. Starting from blank with no sensible defaults, requiring a chain of configuration before use.
4. Error messages in jargon or English (e.g. `INVALID_PAYLOAD`, "format should be HH:mm") that don't tell the user how to fix it.
5. Distinguishing states by color alone.
6. More steps than necessary, or requiring the user to remember info from a previous step.
7. Making the user shuttle the same data across multiple pages.
8. Treating "wait for user feedback then fix" as the fallback: users usually can't name the right control, so such defects stay until UAT or even after launch.
9. Writing control names and handwritten formats directly into the requirement list or TO-BE doc (e.g. "fill several times in a text box") and carrying them into implementation. Such implementation claims should be rewritten into business semantics in Stage 1.
10. The control renders but the value doesn't flow back: only the data model is updated without rebuilding the loop-rendered display array, or a format-requiring native control gets an empty initial value, so the UI shows nothing after selection and reopens to blank. The user says "can't enter it," while automated tests that only count controls pass green. **The root cause of the first UAT rework.**
11. Treating "swap the control form" as fixing an interaction failure: date not clickable → switch to time → then selector, spinning within sibling controls without checking whether the target channel supports the component's interaction. **The root cause of the third rework.**
12. Only verifying in code and tests, never clicking once in the channel the user actually uses; or, when a channel genuinely can't be verified, assuming it works at delivery anyway.

## Control value-flow-back: the loop from selection to store (Stage 4 required, Stage 5 must verify)

**The criteria**: after the user selects, the UI **immediately** shows the chosen value; closing and reopening doesn't lose it; editing an existing record echoes it; saving stores the correct data; no hand-typed format needed anywhere. Missing any one of the five counts as a defect, even if the control itself was chosen right.

**Four common breakpoints**:

| Breakpoint | Typical symptom | Fix |
|------------|-----------------|-----|
| Invalid initial value | An empty form passes `''` to date / time / enum-index controls, so the native control won't open or echoes wrong | Give a valid default (today / 09:00 / index 0), but **don't write it into the to-save form**, to avoid faking a selected value |
| Display out of sync | The view is loop-rendered from derived arrays like `fields` / `options`; the change event only does `setData({ form })` and the array isn't rebuilt | The change function returns both the new data and the rebuilt view array, committed in one `setData` |
| Data changed but not echoed | The data model is right but the UI still shows the placeholder, so the user judges "didn't enter" | The display layer uniformly reads the flowed-back field, not the snapshot from when the form opened |
| Index and id not converted | The selector returns an index and stores it directly into a business field; or editing can't map an id back to the selected item | Do index ↔ business id mapping in the pure logic layer, and look up the index when editing |

**Platform note**: a mini program's `picker mode="date" / "time"` `value` needs a valid format string, and `mode="selector"`'s `value` needs an index; a Web `input type="date"` needs `YYYY-MM-DD`. Initial-value forms differ by platform — **confirm the platform first, then set the initial value**; don't hard-apply one platform's writing to another.

**Testability requirement**: extract "select → state update → display refresh" into a pure logic module independent of platform APIs (e.g. `course-form.js`'s `fieldList()` / `applyField()`); the page only passes the event value in and `setData`s. Then behavior-level cases can directly assert "after selection the field's displayed value changes," instead of counting tags or reading wording.

**Test stance**: static assertions (how many pickers, is there a placeholder, is there a bindchange) **cannot replace interaction verification**; the system-layer usability walkthrough must actually walk "select → display → save," and there must be behavior-level cases. All-green automation doesn't mean UAT can be skipped — this rework was found by a real person at a glance after 77 cases were green.

## Usability baseline for non-technical / elderly users

- Large fonts, large tap areas, main actions done in one step
- Sensible defaults with add/remove, no forcing optional fields
- Instant validation with business-language hints that say "change it to what"
- Clear feedback for key actions (success and failure, once each)
- Terms in the user's own words; no technical nouns in the interface
- No training needed for first use; the main flow can be followed by looking at the screen
- Structured data produced by controls; the program side receives structured values directly and **no longer parses user-typed text**

## Stage 4 coding self-check list (go through item by item before submitting)

- [ ] Every input is checked against the decision table; structurable data isn't in a text box
- [ ] The platform is confirmed, using its native controls or the correct combination
- [ ] Multiple records use an add/remove item group with defaults and a limit
- [ ] Error messages are in business language and say how to fix
- [ ] The user persona (age, technical level, device, frequency) is turned into concrete font size / step count / defaults
- [ ] The program side receives structured values; there is no code that "parses user-typed text"
- [ ] Format-requiring controls have valid initial values in an empty form, and defaults won't be mistaken for user-selected values
- [ ] The change event updates both the data model and the UI display; loop-rendered / derived arrays rebuild with the data
- [ ] Editing an existing record echoes original values; selector indexes and business ids convert correctly
- [ ] "Select → display → save" is extracted into a pure logic module with behavior-level cases, not just static assertions
- [ ] The main flow is walked from a non-technical perspective, needing no jargon or format knowledge
- [ ] A runtime-channel capability check table is produced: target channel, whether each structured control supports interaction, basis, alternative
- [ ] Channel-unsupported controls are built from basic components, not swapped into sibling control forms
- [ ] Every control has been clicked through in the target channel (open → select → display → save → echo on edit) and the result recorded

## Connection to the six stages

| Stage | Action |
|-------|--------|
| 1 Requirements | Record the user persona; **rewrite control and format claims in the user's words into business semantics**, record stripped items (implementation-claim stripping record); the requirement list contains no control names |
| 3 Process optimization | Write the persona into an **interaction-constraint list** and confirm it with the TO-BE; don't write unverifiable phrases like "make the UI simple" |
| 4 Coding | First do the runtime-channel capability check and write the check table to disk, then choose controls per this guide and go through the self-check list; upstream control names are not a basis for selection; verify the "select → display → save" loop and extract it into testable pure logic; click through each control in the target channel; control choice doesn't need user approval, business rules still need confirmation |
| 5 Software testing | System tests add a "non-technical usability walkthrough," done in the channel the user actually uses; verify each control: select → UI updates immediately → reopen doesn't lose → edit echoes → save to store; behavior-level cases required, static assertions don't pass; UAT uses two sets of criteria by technical background (technical reviewers get root causes, non-technical reviewers only check whether it's clickable) |
| 6 Publish & deliver | The usage guide describes operations step by step, not control terminology; smoke verification includes "the main flow completes with no jargon" |

## Case (where this guide came from)

Course-management mini program trial run: Stage 1 identified constraint C1 "some teachers are elderly," and Stage 3 designed the objection as "structured available times," but in Stage 4 the "time doesn't work" flow used a `<textarea>` making the teacher hand-type `2026-12-12 14:00 16:00` and split it by spaces. After preview, the user could only say "don't use a text box" — they couldn't name which control or combination to use. It was revised to a `picker mode="date"` + two `picker mode="time"` add/remove item group, with assembly and validation extracted into a pure logic module for automated coverage.

**Conclusion**: the persona identification and process design were both right; what was missing was the hard constraint carrying the persona from Stage 1 all the way to Stage 4. Control judgment is the AI's job and can't be offloaded to a non-technical user.

**Second finding (re-play of the new skill's decisions, 2026-12-03)**: isolating the inputs surfaced that Stage 1's requirement R5 still said "fill several available times in a text box," and Stage 3's 7.5 still said "the objection input supports text" — the wrong presumption was left in the requirement and design material. The new Stage 4 discipline ruled correctly and stripped it, but the more reliable fix is to **rewrite the control wording into business semantics in Stage 1** ("the teacher submits several available time ranges"), stopping the wrong presumption from spreading downstream at the source. This fed `interview-design.md`'s "implementation claim → business semantics rewriting" and SKILL.md's Stage 1 requirements-wording discipline.

**Third finding (first UAT fail, 2026-12-03)**: Stage 5's first round had 77 automated cases green, yet a real-person UAT still found that the org-side new-course page's "class date, start time, end time can't be entered." The root cause wasn't the wrong control, but that the form's `fields` array was loop-rendered and `onField` only did `setData({ form })` without rebuilding `fields`, so the picker's displayed value stayed at the initial empty value; and `value=""` gave the native picker no valid initial value. The system-layer ST-07 static walkthrough only counted pickers and checked for format placeholders, **without verifying whether the value flowed back to display**, so it missed it. The same round also surfaced that "teacher" was still a text input (residual L-003 unclosed). Fix: added `course-form.js` (`applyField` returns both form and the rebuilt fields) and `teacher-directory.js` (directory picker), strengthened the ST-07 assertion, and added 12 behavior-level cases — 89/89 passed.

**Conclusion**: picking the right control is only the first step; the control value must flow back to display, be saveable, and be echoable, with behavior-level cases. Static walkthroughs can't replace interaction verification, and automation can't replace real-person UAT. This fed this guide's "control value-flow-back" section, SKILL.md's Stage 4/5 discipline and gates, and `test-case-template.md`'s value-flow-back specialty cases.

**Fourth finding (the same symptom a third time, 2026-12-03)**: the user reported a third time that "date and time controls still aren't clickable." This time, instead of changing code, we checked the platform implementation and found a hard-coded notice in the preview service's transpiler source: `picker selector doesn't support H5 interaction yet, please verify in WeChat DevTools or on a real device`. In other words, the previous two rounds of swapping `mode` from date/time to selector could never have worked — **no picker dispatches interaction in that channel**.

**Three-layer root cause**: ① selection only looked at "does the native have it," not "does the channel support it"; ② verification only looked at static structure and pure logic, bypassing rendering and event dispatch; ③ attribution order was wrong, suspecting business code before channel capability.

**Discriminating signal**: buttons, mask close, and list switching on the same page all work, but only one class of component doesn't → channel capability gap.

**Fix**: replaced everything with `view` + `bindtap` option panels (the same mechanism as the interactions already verified clickable on that page), and added the "runtime-channel capability check table + in-channel click-through" gate. Also made UAT criteria tier by technical background: non-technical users only need "everything clickable and the flow completes," while technical users want "why it happened and whether it will happen again."
