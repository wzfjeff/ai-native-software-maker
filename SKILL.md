---
name: ai-native-software-maker
display_name: AI原生软件设计师
display_name_zh: AI原生软件设计师
display_name_en: AI-Native Software Designer
version: 1.0.2
description: End-to-end AI-native software delivery workflow. Dig out real needs from user scenarios, analyze and discuss the current process with the user, optimize the process into an AI-native form, then code and write test cases in sync, run basic general software testing, and finally publish and deliver (local run and on-disk delivery doc pack by default; publish as an online app only when an online link is needed). Use it when a user describes a business or life scenario and wants to automate or tool-ify it, complains the current process is inefficient and wants improvement, asks to optimize a process or hand it to AI, or directly asks for a small tool / mini program / internal system / software. Emphasizes staged confirmation, AI-native design, and a test-and-release closed loop, and forbids skipping requirements and process optimization to code directly. Stage 1 first rewrites the user's control and format claims into business semantics; by default, proactively pick the right interactive controls and combination solutions for non-technical users. Control values must flow back to the UI and be verified by behavior-level test cases. Stage 4 first checks which control interactions the target runtime channel supports and actually clicks through them in that channel. UAT uses two sets of criteria by the reviewer's technical background (technical reviewers need root causes; non-technical reviewers only check whether everything is clickable).
description_zh: 端到端 AI 原生软件交付工作流。从用户场景挖掘真实需求，分析与用户讨论现有流程，把流程优化为 AI 原生形态，再据此编码并同步生成测试用例，完成基础通用软件测试，最后发布交付（默认本地运行并落盘交付文档包，需要在线链接时才发布为在线应用）。当用户描述业务/生活场景并想自动化或工具化、抱怨现有流程低效想改进、要求优化流程或让流程交给 AI 来做、或直接提出做一个小工具/小程序/内部系统/软件时使用。强调分阶段确认、AI 原生设计与测试发布闭环，禁止跳过需求与流程优化直接写代码；阶段 1 先把用户说的控件与格式主张转写成业务语义，默认按非专业使用者主动选对交互控件与组合方案；控件取值必须回流显示并通过行为级用例验证；阶段 4 先核对目标运行通道支持哪些控件交互并在该通道内实点，UAT 按验收人技术背景分两套口径（专业方要根因，非专业方只看能不能点通）。
description_en: End-to-end AI-native software delivery workflow with six gated stages, from requirement mining and AS-IS analysis to TO-BE redesign, coding with synchronized tests, testing, and release. Trigger when a user wants to automate a business or everyday scenario, complains about an inefficient process, asks to hand a process to AI, or requests a small tool, mini program, internal system, or software. Local execution with an on-disk delivery package is the default; publish online only for a requested shareable link. Enforce staged sign-off and never code before requirements are complete and the process is optimized. Stage 1 rewrites widget and format demands into business semantics and picks native controls for non-technical users; control values must flow back to the view and pass behavior-level tests.
metadata:
  display_name: AI原生软件设计师
  display_description: 端到端 AI 原生软件交付六阶段工作流：需求挖掘、流程优化、编码、测试与发布，把业务或生活场景做成可用的小工具、内部系统或在线应用。
---

# AI-Native-Software-Maker

> **You think, I do.**

## Overview

Turn a user's vague "I want to build X" or "my current process is a pain" into working, tested, delivered software. Core discipline: **no code until the requirements are complete, no code until the process is optimized**; first dig out the real needs, then optimize the process to fit AI-native characteristics, and only then code, test, and release.

> **Default user assumption**: the requester and the end user are usually not software professionals. They cannot name controls and cannot offer correct change requests. Control selection, combination solutions, and interaction forms are the AI's professional responsibility — **get them right in the first version**, not after the user's feedback. Business rules still require user confirmation. See `references/ui-control-selection.md`.

> **Acceptance criteria vary by technical background**: technical users, when the same or a similar defect appears a second time, need to know the **root cause** (symptom, cause, impact scope, fix and regression evidence, whether similar risks remain); non-technical users (the elderly, children, front-line business staff) only care whether **every function is clickable, whether clicking produces a response, and whether the main flow can be completed** — and they cannot tell apart concepts like local-static, cloud hosting, or preview channel. Stage 1 records the technical-background tier; Stage 5 picks the acceptance checklist and wording accordingly. **Never trade a technical limitation for a passing acceptance.**

## When to use

- The user describes a business or life scenario and wants to automate or tool-ify it
- The user complains the current process is tedious, inefficient, or error-prone and wants it improved
- The user directly asks to "build a small tool / mini program / internal system / software"
- Any development task that needs the full loop from requirements to release

## Workflow overview

Six stages. **You must confirm with the user at the end of every stage before moving to the next** (staged confirmation).

| Stage            | Goal                          | Output                              | Confirmation point |
| ---------------- | ----------------------------- | ----------------------------------- | ------------------ |
| 1. Requirements  | Interview to clarify real needs, drop fake needs | Requirement list + success criteria + drop record | Requirements understood |
| 2. Current process | Draw the AS-IS accurately     | Current process + pain-point list   | Current state accurate |
| 3. AI-native optimization | Design the TO-BE process | New process + human-AI division of labor | New process approved |
| 4. Code & test cases | Implement + write tests in sync + channel check | Code + test cases + channel check table | Implementation ready |
| 5. Software testing | Auto-run tests + coverage gate + defect loop + tiered UAT | Comprehensive test report (metrics + root causes) | Tests pass |
| 6. Publish & deliver | Deliver working software and docs (local run by default) | Release artifact + delivery doc pack (on disk) | User can use it and knows how |

> Key discipline: **do not skip stages 1–3 and start coding.** Stage 3 "AI-native process optimization" in particular is what distinguishes this skill from ordinary development.

> Who executes what: coding, test-script generation, and test runs in stages 4–5 are **automatically executed by the AI agent** — the user does not write code or run tests manually. The interviews in stages 1–3, the confirmation gate at every stage, UAT in stage 5, and the final acceptance in stage 6 must involve real people and cannot be done by the AI.

## Stage 1: Requirements

Goal: through careful interviewing, turn the user's vague scenario description into clear, verifiable, traceable real requirements, and drop fake ones.

How:

1. Interview deeply with the four-step funnel (see `references/interview-design.md`): empathize with the current state → dig into pain points → clarify value → confirm boundaries; borrow "staged confirmation + value-oriented + traceable requirements" from international consulting firms' delivery methodology.
2. Adjust the interview approach to the audience — children, teenagers, non-technical adults, and the elderly need different questioning (see `references/interview-design.md`). Also record the **user persona** (technical level, **technical-background tier: software-professional / non-technical, including the elderly and children**, age group, device, usage frequency, whether IT support exists). It must carry through to Stage 3's interaction constraints, Stage 4's control selection, and Stage 5's UAT criteria (see the technical-background tier in `references/interview-design.md`).
3. Use the three tests — cost / scenario / value — to identify fake needs and drop those with no pain point, zero cost, or a vague scenario.
4. Record requirements with business use cases and a requirements traceability matrix (see `references/requirement-mining.md`) so every requirement is traceable.
5. **Requirements wording discipline: write only business semantics, never implementation claims.** "text box / dropdown / popup / fill it in format X / such-and-such button" in the user's words are claims about implementation, not requirements. Rewrite each one as "who + in what scenario + what data to submit or obtain + what outcome to achieve"; remove control names and format requirements from the requirement list, and record the original wording and the reason for stripping into the "implementation-claim stripping record" to stay traceable. Control form is decided in Stage 4 by the AI based on the user persona and the control decision table (see `references/interview-design.md`, `references/ui-control-selection.md`).

Output: requirement list (with source / scenario / value / priority, **business semantics only**) + success criteria + fake-requirement drop record + implementation-claim stripping record.

✅ Confirmation gate: restate the requirement list to the user and only continue after "yes, exactly that." **Restate in business semantics only, no control names.** If the user again names a specific control, confirm the business goal and record it as a stripped item, not into the requirement list.

## Stage 2: Current process analysis

Goal: through interview and walkthrough, restore the current (AS-IS) process accurately to lay the ground for optimization.

How:

1. Have the user walk through the current state (think aloud), or sort out the step sequence yourself.
2. Mark each step: who does it, what is done, what the input/output is, where time is lost and where it hurts.
3. Pay special attention to: repetitive manual work, manual handoffs / waiting, information silos, error-prone steps.
4. Borrow the analysis-and-assessment practice from international consulting firms' delivery methodology: don't just list steps — assess each step's cost, risk, and value contribution.

Output: AS-IS process (step list or flow diagram) + pain-point list.

✅ Confirmation gate: check with the user whether the current-state description is accurate. Do not draw the process from imagination.

## Stage 3: AI-native process optimization

Goal: design the TO-BE process on top of AS-IS so the process fits AI-native characteristics. **This is the core stage.**

How:

1. Redesign each step against the AI-native design principles (see `references/ai-native-principles.md`).
2. Make the human-AI division of labor explicit: which steps go to AI/programs automatically, which stay for human review.
3. Re-trace the data flow: where input comes from, what the AI processes, where output goes, how feedback works.
4. Present with an "old vs new process comparison + human-AI division table".
5. Turn the user persona into an **interaction-constraint list** (control form, font size and tap area, step count, defaults, error-message wording) and write it into the TO-BE output as a hard input for Stage 4; do not write unverifiable phrases like "make the UI simple" (see `references/ui-control-selection.md`). TO-BE inherits Stage 1's business semantics; if upstream material still contains control names or format requirements, rewrite them per the Stage 1 rule instead of copying them into design conclusions.

Output: TO-BE process + human-AI division description + data-flow description + interaction-constraint list.

✅ Confirmation gate: only start coding after the user confirms the new process. If the user worries about any AI-ized step, keep it human.

## Stage 4: Code & test cases

Goal: the AI agent automatically implements the approved TO-BE process and writes test cases **in sync** (not appended after the code is done).

How it executes: coding, test-case writing, and happy-path runs are all done automatically by the AI agent — the user does not write code. Tests must be **repeatable automated scripts**, written to disk alongside the code with a run command, not just a test description pasted into the chat.

**Control-selection discipline (default: for non-technical users)**: the requester and end user usually cannot name controls and cannot offer correct change requests, so controls and combination solutions must be chosen correctly in the first version, not left for user feedback to fix.

1. Confirm the target platform first, then use its native controls or the correct combination; when the platform has no single control (e.g. date-time), use a combination — never fall back to a text box.
2. Structurable data must always be produced by controls as structured values. Never make the user hand-type structured data (dates, times, enums, multiple records) in a text box in a fixed format; the program side must not keep code that parses user-typed text.
3. Multiple records of the same structure use an add/remove item group, with sensible defaults, an explicit limit, and instant validation.
4. The user persona must land in concrete design (large fonts, large tap areas, one-step completion, business-language error messages, no training needed).
5. Control form, defaults, validation, and message wording are decided by the AI; value ranges, business rules, and who may do what still require user confirmation. When unsure, offer 2–3 plain-language options for the user to pick — do not ask "which control do you want." **Control names appearing in upstream requirements or design docs are always treated as implementation claims, never as a basis for selection** — base the choice on business semantics + user persona + the control decision table.
6. Before finishing coding, go through the control decision table, anti-pattern list, and self-check list in `references/ui-control-selection.md` item by item.

**Value-flow-back discipline (picking the right control is not enough — the user must see it and be able to save it)**: a control existing ≠ it can take input. Verify the whole chain "valid initial value → select → data update → UI display → save to store" for every control:
1. Format-requiring native controls (date, time, enum index) must have a valid initial value even in an empty form — never pass an empty string; defaults are only for positioning the control and **must not fake a user-selected value**.
2. The change event must update both the data model **and the derived data used for display**; loop-rendered / array-generated views must rebuild with the data, otherwise the user sees nothing change and judges it "can't be entered."
3. Editing an existing record must echo the original values; selector-type controls must correctly convert between index and business id.
4. Extract "select → state update → display refresh" into a pure logic module independent of platform APIs and write behavior-level cases for it; **do not rely on static checks only** (counting controls, checking placeholders, reading event names), and do not rely on UAT to catch it. See `references/ui-control-selection.md`.

**Runtime-channel discipline (check what the channel supports before choosing controls; check the root cause before changing code)**: whether a control is clickable depends on whether the **runtime channel the user actually uses** implements its interaction — not on whether the platform docs list the control.

1. List the **target runtime channel** for this task (in-app preview / embedded H5 / browser / IDE simulator / real device / desktop client), and check each structured control against that channel's component support list; go by the channel implementation (renderer or transpiler source, official capability notes), **not by "does the native platform have it."**
2. When the channel does not support a component's **interaction**, build it yourself from basic components (e.g. an option panel made of `view` + `bindtap` + `wx:for`) — **do not keep swapping among sibling control forms** (date → time → selector); changing form does not change the channel's capability.
3. Before delivery, **actually click through** each control in that channel: open → select → display immediately → save → echo on edit. All-green static assertions and all-green pure-logic cases do not mean it is interactive.
4. Produce a **runtime-channel capability check table** (control / channel / supports interaction / basis / alternative) and write it to disk with the code, as the basis for Stage 5's click-through.
5. When a channel genuinely cannot be verified (e.g. an un-logged-in preview environment), state in the delivery notes "this channel is unverifiable; verify in channel X" — never assume it works.

**Root causes (three layers, from this skill's rework records)**:

- **Wrong basis for selection**: only asked "does the platform have this control," not "has the channel the user is on implemented its interaction."
- **Wrong way to verify**: static assertions (counting tags, checking binding names) and pure-logic cases bypass rendering and event dispatch, so they cannot find "the control is there but not clickable."
- **Wrong order of attribution**: when "not clickable" appeared, we first suspected the data flow and control form and kept swapping modes, instead of checking the channel implementation first — which is why the same symptom got fixed three times.

**Discriminating signal**: other interactions on the same page work (buttons, mask close, list switching all fine) but only one class of component is unusable → strongly points to a channel capability gap, not a business-code defect.

**Order of handling**: check the channel support list and renderer implementation → build the interaction from basic components, or switch to a channel that can be verified (IDE simulator / real device) → only then suspect business code. See `references/ui-control-selection.md`.

**How:**

1. First do the **runtime-channel capability check** and write the check table to disk, then decompose modules/functions per the TO-BE process and nail down the tech choice and directory structure.
2. Write the code, keeping modules clean and key logic testable.
3. Write test cases in sync (template in `references/test-case-template.md`) covering: happy paths, boundary values, invalid inputs, key business rules; pick a test framework and turn the cases into scripts. **Also write behavior-level cases for control value-flow-back**: selecting a value refreshes the displayed value synchronously; defaults do not enter the to-save data; editing echoes original values; everything from control values passes business validation and lands in the store (see `references/test-case-template.md`).
4. Auto-run the happy path, then refine details.
5. Actually click through each control in the target runtime channel once by hand, and record the result (open / select / display / save).
6. Record the test scripts' run commands and dependencies, the channel check table, and the click-through results into the delivery doc pack.

Output: runnable code + on-disk automated test scripts + test case list + run command.

✅ Confirmation gate: the code runs locally, the test scripts are repeatable and the cases are complete, and the interactive controls fit the user persona (no need for the user to speak jargon to operate); **every control's select → display → save loop is verified, and value-flow-back behavior-level cases pass**; **every control has been clicked through in the target runtime channel, and the runtime-channel capability check table is on disk** — then move to testing.

## Stage 5: Software testing

Goal: verify the software with an "agile small-version fast iteration" test system covering unit tests (with coverage), lightweight integration tests, system tests, regression tests, and UAT, and produce a comprehensive report with test metrics.

How it executes: test-script runs, result collection, and metric summarization are done automatically by the AI agent. The coverage gate is **line coverage ≥ 80% and branch coverage ≥ 70% on core modules** (small tools may relax, but key logic must be covered — see `references/test-case-template.md`). UAT must be done by real users and cannot be signed off by the AI.

How:

1. Unit tests + coverage: auto-run unit tests on key functions/modules, collect line/branch coverage as the quality gate for fast iteration (see `references/test-case-template.md`).
2. Lightweight integration tests: only test key interfaces and data flows between modules, no heavy full integration, so changes can be verified quickly.
3. System tests: treat the software as a whole and verify end-to-end functions, boundaries, and exceptions in an environment close to real; also do a non-technical-perspective usability walkthrough (the main flow can be completed with no jargon or format knowledge — see `references/ui-control-selection.md`). **The usability walkthrough must verify the "select → display → save" loop**: actually select each control and confirm the UI updates immediately, reopening does not lose it, editing echoes it, and saved data is correct; counting controls or checking wording does not pass — there must be behavior-level cases. **The walkthrough must happen in the runtime channel the user actually uses** (in-app preview / browser / real device), not only simulated in test code. All-green static assertions do not equal interactive usability, and UAT is still irreplaceable (see `references/test-case-template.md`).
4. Regression tests: on every change / every small version, regress the critical paths to make sure nothing existing broke.
5. UAT: ask real users (the end users) to accept against business scenarios and confirm "this is what I want." **Use two sets of criteria by the reviewer's technical background, never mixed** (checklist in `references/test-case-template.md`):
   - **Technical background (software / IT)**: beyond functional acceptance, when the same or a similar defect appears a **second time**, the root cause must be given — symptom, cause (including runtime-channel / platform-layer reasons), impact scope, fix, regression evidence, whether similar risks remain; replying only "fixed" is not acceptable. What they accept is "whether the problem is truly solved."
   - **Non-technical background (the elderly, children, front-line business staff, etc.)**: only look at whether business actions can be completed — everything visible is **clickable, clicking gives feedback**, the main flow can be completed, results meet expectations. Do not ask them to judge technical concepts; **do not explain with "local-static / cloud hosting / preview channel / transpilation";** as long as any control is unclickable, it fails, and "this is a static-version limitation" cannot be traded for a pass.
   - The acceptance record must state the **reviewer's background tier** and the checklist version used; self-check a checklist for non-technical reviewers before handing it over — it must contain no jargon.
6. Defect loop: find defect → record in the defect table → fix → regress critical path → re-verify, looping until the gate is met; unfixable ones are listed as residual issues, with the impact and workaround explained to the user and agreed upon.
7. Summarize metrics across all test layers and produce a comprehensive test report (coverage, per-layer pass rates, defect statistics, UAT conclusion, release recommendation) — template in `references/test-case-template.md`.

Output: comprehensive test report (with test metrics) + defect loop record; the report is archived to disk as part of the delivery doc pack.

✅ Confirmation gate: critical paths pass, coverage meets the gate, **control value-flow-back cases pass**, **click-through in the target runtime channel passes**, **UAT reaches agreement under the matching background criteria** (technical reviewers got the root-cause explanation; non-technical reviewers confirmed "everything is clickable and the flow completes"), no blocking/severe residual defects, and remaining issues are explained to the user — then move to release.

## Stage 6: Publish & deliver

Goal: deliver the software and its docs to the user for use. **The default exit is local run (local delivery, no public internet)**; only when the user explicitly needs a shareable link do you call the "publish as app" capability to publish as an online app; the target environment for "package deployment" must be confirmed with the user first, with no platform pre-assumed.

How:

1. Go through the release checklist (see `references/release-checklist.md`): code, config, security, docs, backup.
2. Choose the release method and confirm with the user: local run (default, give the start command) / package deployment (confirm the target environment first) / publish as an online app (only when an online share link is needed, via the "publish as app" capability). Comparison table in `references/release-checklist.md`.
3. Do smoke verification after release to make sure the user can get started directly.
4. Generate the **delivery doc pack and write it to disk** (not just a paragraph in chat), delivered with the release artifact, containing at least:
   - Usage guide: how to start/access, how to use, common questions (for the end user; the non-technical version only says "click where, what happens" — channel limits, static/cloud and other technical boundaries go into the deployment & environment notes, not explained in the usage guide)
   - Deployment & environment notes: dependencies, config items, start command, test run command, backup and rollback
   - Test report: the Stage 5 comprehensive test report and residual-issue list
   - Requirement list archive: requirement list, success criteria, requirements traceability matrix, fake-requirement drop record, implementation-claim stripping record
   - After code or process changes, the docs must be updated in sync before delivery
     Templates and the on-disk list in `references/release-checklist.md`.

Output: release artifact (locally runnable / deploy package / online link) + on-disk delivery doc pack.

✅ Confirmation gate: the task is done only when the user confirms it works and they know how to use it, and the doc pack is readable and consistent with the actual artifact.

## Resources

- `references/interview-design.md` — interview design methodology and fake-requirement identification (including audience-specific strategies, implementation-claim rewriting, borrowing from international consulting firms' methodology)
- `references/requirement-mining.md` — questioning toolkit, business use case, and requirements traceability matrix templates
- `references/ai-native-principles.md` — AI-native process optimization principles and anti-patterns
- `references/ui-control-selection.md` — control-selection decision table for non-technical users, value-flow-back discipline, **runtime-channel capability check and click-through discipline**, anti-patterns, and the Stage 4 self-check list
- `references/test-case-template.md` — test cases (including the control value-flow-back specialty and the runtime-channel click-through specialty), the **UAT checklist tiered by technical background**, defect records, and comprehensive test report template
- `references/release-checklist.md` — release checklist and delivery doc pack template
