# Test cases, defect records & comprehensive test report templates

Used in Stage 4 (turn test cases into repeatable automated scripts) and Stage 5 (auto-run tests, record defects, summarize metrics).

## Test layers (agile small-version fast iteration)

Proceed in five layers, each with a different purpose, together satisfying "small-version fast iteration" quality assurance:

| Layer | What it tests | Trait | When required |
|-------|---------------|-------|----------------|
| Unit test + coverage | Correctness of a single function/module's logic | Automated, fast, quantifiable | Key algorithms, parsing, computation |
| Lightweight integration | Key interfaces and data flows between modules | Only key connections, no heavy full integration | Multiple modules connect |
| System test | Whole end-to-end function, boundaries, exceptions | Close to real environment | Core main flow required |
| Regression | Whether existing functions broke | Regress critical paths on every change/version | Every iteration |
| UAT | Real users accept against business scenarios | User view, confirms "this is what I want" | Required before release |

**Execution mechanism**: Stage 4 turns cases into automated scripts stored with the code and gives the run command; Stage 5 has the AI agent auto-run scripts and collect output and metrics. Only UAT and the per-stage confirmation gates need real people.

## Key points per layer

### 1. Unit test + coverage

- Cover key functions/modules: happy paths, boundary values, invalid inputs, key business rules.
- Run coverage: look at both line coverage and branch coverage.
- Coverage gate (forced by the main workflow): line coverage ≥ 80% and branch coverage ≥ 70% on core modules; small tools may relax, but key logic must be covered and the relaxation reason must be written into the comprehensive test report.

### 2. Lightweight integration test

- Only test key interfaces and data flows between modules, no full integration.
- Focus: interface contract (input/output format), whether data flows correctly, whether it degrades on exceptions.
- Keep it lightweight so changes can be verified quickly.

### 3. System test

- Treat the software as a whole and verify end-to-end functions in an environment close to real.
- Cover: core main flow, boundaries and exceptions, compatibility (environment/input), performance and stability (a small version can do smoke-level only).
- The non-technical usability walkthrough must include **control value-flow-back** (see 3.1), actually selecting each control and confirming the display updates.

### 3.1 Control value-flow-back specialty (Stage 4 must write, Stage 5 must run)

Picking the right control doesn't mean it can take input. Extract "select → state update → display refresh" into a pure logic module independent of platform APIs, and write behavior-level cases for each control family, at least covering:

| Must assert | What it exposes when failing |
|-------------|------------------------------|
| An empty form gives the control a valid initial value, and the default is **not written into** the to-save data | The native control won't open / the user didn't select but it got saved |
| After simulating a selection, the returned data and the **display field array refresh in sync** | The UI doesn't change; the user judges "can't enter" |
| Selecting multiple controls of the same kind in sequence doesn't overwrite each other | Start/end times, multiple items cross-contaminate |
| Editing an existing record echoes original values; selector index ↔ business id converts correctly | The edit page is blank or shows internal codes |
| Invalid indexes / out-of-range values don't write dirty data | Validation fails, wrong data stored |
| Everything from control values passes business validation and stores (end-to-end) | The data chain breaks at the last link |

**Forbidden**: using only static assertions (counting tags, checking placeholders, reading event-binding names) in place of behavior-level cases, or leaving such interaction defects for UAT to find. Static walkthroughs are supplementary, never a standalone pass basis. System-layer cases must explicitly assert "the displayed value changes after selection," and the comprehensive test report lists this result separately.

### 3.2 Runtime-channel click-through specialty (Stage 4 must do, Stage 5 must run)

A control can render in code and pass pure-logic cases yet still not be clickable — because the **target runtime channel** doesn't implement the component's interaction. System tests must include one "click-through in the channel the user actually uses":

| Must confirm | What it exposes when failing |
|--------------|------------------------------|
| The channel capability check table is produced, stating per control whether interaction is supported and the basis | Selection rests on assumptions; rework is inevitable |
| Opening each structured control in that channel pops up selectable options | The control is there but unresponsive; the user judges "unusable" |
| After selecting, the UI shows the value immediately; closing the panel and reopening keeps it | The value didn't flow back; the user repeats the operation |
| After saving, re-entering reads the correct value | The data chain breaks at the store |
| Editing an existing record echoes original values | The edit page is blank or shows internal codes |

**Forbidden**: using static assertions (counting tags, checking binding names) or pure-logic cases in place of in-channel click-through; when a channel genuinely can't be verified, state "unverifiable" and where to verify in the report and delivery notes — never assume it works.

### 4. Regression test

- Regress critical-path cases on every change / every small version, making sure nothing existing broke.
- Prioritize: core main flow, modules that failed before, modules affected by this change.

### 5. UAT (User Acceptance Test)

Have real users walk through business scenarios and confirm "this is what I want." **Use two sets of criteria by the reviewer's technical background, never mixed**; with multiple user types in one project, do both.

#### 5.1 Technical background (software / IT related)

- Focus: whether functions pass, whether boundaries are covered, whether residual risks are acceptable.
- **When the same or a similar defect appears a second time, the root cause must be given**: symptom, cause (including runtime-channel / platform-layer reasons), impact scope, fix, regression evidence, whether similar risks remain. Replying only "fixed" counts as undelivered.
- The checklist may contain jargon and reproduction paths; they may ask to see the test report, defect records, and code.

#### 5.2 Non-technical background (the elderly, children, front-line business staff, etc.)

- Focus: **everything visible is clickable, clicking gives feedback, the main flow completes, results meet expectations**.
- The checklist only lists business actions, e.g. "can you pick a date here," "do you see it immediately after picking," with no control names and no channel names.
- **Forbidden** to explain with "local-static / cloud hosting / preview channel / transpilation"; do not ask them to judge technical issues.
- As long as any control is unclickable, it fails; **never trade a technical boundary for a pass**.

#### 5.3 Common requirements

- Conclusion is one of three: pass / conditional pass (list conditions) / fail (list reasons).
- The record must state the **reviewer's background tier**, the checklist version used, and the execution time.
- UAT must not be signed off by the AI; the AI can organize checklists and restate conclusions, but not substitute for judgment.

## Test case template

One table per case, covering: happy path, boundary value, invalid input, key business rule.

```
### Case TC-001
| Field | Content |
|-------|---------|
| ID | TC-001 |
| Layer | unit / integration / system / regression / UAT |
| Module | login |
| Precondition | an account already registered |
| Steps | 1. open login 2. enter correct account/password 3. click login |
| Input data | account/password |
| Expected result | login succeeds, redirects home |
| Actual result | (fill after execution) |
| Status | pass / fail / blocked |
| Note | relates to requirement R1 |
```

## Boundary & exception test points

- Empty input, overlong input, special characters
- Quantities of 0, 1, and very large values
- Time spanning days, months, time zones
- Concurrency / duplicate submission
- External dependency unavailable (network, file, API)

## Defect record template

| Field | Content |
|-------|---------|
| ID | BUG-001 |
| Related case | TC-001 |
| Severity | blocking / severe / minor / suggestion |
| Symptom | reproduction steps + actual result |
| Expected | what it should be |
| Root cause | (fill after locating) |
| Status | to-fix / fixed / verified |

## Comprehensive test report template

Used at the end of Stage 5, fed back to the user. Must include these metrics:

```
# Comprehensive test report

## 1. Version & scope
- Version / iteration:
- Test scope (functions covered this round):
- Test environment:

## 2. Metrics overview
| Metric | Value | Gate/target | Conclusion |
|--------|-------|-------------|------------|
| Unit line coverage | __% | ≥ gate | met/not met |
| Unit branch coverage | __% | ≥ gate | met/not met |
| Unit pass rate | __% | 100% | pass/fail |
| Integration pass rate | __% | 100% | pass/fail |
| System case pass rate | __% | ≥ 95% | pass/fail |
| Regression pass rate | __% | 100% | pass/fail |
| UAT result | pass/conditional/fail | pass | pass/fail |
| Defects: total / fixed / residual | __ / __ / __ | no blocking/severe residual | met/not met |

## 3. Defect statistics
| Severity | Count | Fixed | Residual | Note |
|----------|-------|-------|----------|------|
| Blocking | | | | |
| Severe | | | | |
| Minor | | | | |
| Suggestion | | | | |

## 4. Residual issues & risks
- Issue 1: impact + workaround
- ...

## 5. Conclusion & release recommendation
- Conclusion: releasable / conditionally releasable / not releasable
- Recommendation: next action

## 6. User acceptance (UAT)
- Reviewer / background tier (technical / non-technical):
- Checklist version used:
- Conclusion: pass / conditional pass / fail
- Non-technical criteria: is every control clickable, does the main flow complete:
- Technical criteria: root-cause explanation for repeat defects (symptom / cause / impact / regression evidence):
- User feedback:
```

**Gate**: all critical-path cases pass, coverage meets the gate (core modules line ≥ 80% / branch ≥ 70%; small-tool relaxation needs a stated reason), UAT reaches agreement, no blocking/severe residual defects — then enter Stage 6.

## Comprehensive test report filled example

The following is a filled example with fake data, showing what the complete output looks like (project: store daily sales auto-summary tool, second small version v0.2):

```
# Comprehensive test report

## 1. Version & scope
- Version / iteration: v0.2 (second small version)
- Test scope: daily summary, cross-store merge, Excel export, exception alerts
- Test environment: local dev environment + one store's real-data trial run

## 2. Metrics overview
| Metric | Value | Gate/target | Conclusion |
|--------|-------|-------------|------------|
| Unit line coverage | 86% | ≥ 80% | met |
| Unit branch coverage | 72% | ≥ 70% | met |
| Unit pass rate | 100% | 100% | pass |
| Integration pass rate | 100% | 100% | pass |
| System case pass rate | 96.7% | ≥ 95% | pass |
| Regression pass rate | 100% | 100% | pass |
| UAT result | pass | pass | pass |
| Defects: total / fixed / residual | 7 / 6 / 1 | no blocking/severe residual | met |

## 3. Defect statistics
| Severity | Count | Fixed | Residual | Note |
|----------|-------|-------|----------|------|
| Blocking | 0 | 0 | 0 | — |
| Severe | 2 | 2 | 0 | amount precision, export format garbling, both fixed |
| Minor | 4 | 3 | 1 | residual: cross-month report generated after 23:00 on the last day of a month occasionally hits a boundary issue |
| Suggestion | 1 | 1 | 0 | date-picker interaction polish |

## 4. Residual issues & risks
- Issue 1 (minor): month-end boundary occasionally picks the wrong month. Impact: only when auto-generating late at month-end. Workaround: manual re-check once this month-end, fix next version.

## 5. Conclusion & release recommendation
- Conclusion: releasable
- Recommendation: v0.2 is releasable now; the residual minor defect goes into next version's fix list.

## 6. User acceptance (UAT)
- Reviewer: store manager
- Conclusion: pass
- User feedback: saves about 1.5 hours vs manual reconciliation; would like a weekly report added.
```
