# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-12-19

### Fixed

- Stage 1 requirement confirmation could be printed twice in one turn (e.g. two identical "一、项目范围（最终锁定版）" blocks). The skill asked for the Stage 1 output and then asked to "restate" it at the confirmation gate, while the interview flow also asked for a restate-and-confirm after every step and every round — the model executed all of them and pasted the same list again.
- Added a **no-duplicate output discipline** to `SKILL.md`: a stage's output is written once; the confirmation gate presents that same output instead of writing a second restatement; revisions output only what changed; never post a draft and a "final version" in the same turn.
- Stage 1 output is now named the **Requirements Confirmation Sheet** (written once, output only once); the gate wording in `SKILL.md`, `references/requirement-mining.md` and `references/interview-design.md` no longer asks for a second restatement, and per-step / per-round confirmations restate only what is new or changed.
- The same wording is synced to the three prompts, the expert agent prompt and the Chinese source package.

### Changed

- `version` in `SKILL.md` frontmatter bumped to **1.0.4**.

## [1.0.3] - 2026-12-16

### Changed

- `description` in `SKILL.md` frontmatter is now Chinese (same text as `description_zh`). The Doubao desktop client showed an English description on local installs and in the cloud because it reads `description` / `description_en`; `description_en` keeps the English text for English tools.
- `version` in `SKILL.md` frontmatter bumped to **1.0.3**.

## [1.0.2] - 2026-12-16

### Added

- `metadata.display_name` / `metadata.display_description` in `SKILL.md` frontmatter, following the Doubao Skills spec. The Doubao desktop client shows the skill as **AI原生软件设计师** instead of the Title-Cased name (`Ai Native Software Maker`).

### Changed

- `version` in `SKILL.md` frontmatter bumped to **1.0.2** to match the release tag.

## [1.0.1] - 2026-12-16

### Changed

- Doubao wording aligned with the desktop app's two entry points: the **"New Work Task" mode (新工作任务)** loads the full skill package (SKILL.md + six references); the **"New Chat" mode (新对话)** pastes `prompts/doubao-prompt.md`. Updated the compatibility matrix, import instructions (Method 2) and the Doubao prompt scope lines.
- `SKILL.md` frontmatter now carries `display_name`, `display_name_zh`, `display_name_en`, `version`, `description_zh` and `description_en`, matching the WorkBuddy package-upload fields.
- Chinese display name set to **AI原生软件设计师** (English: AI-Native Software Designer).
- `version` in `SKILL.md` frontmatter bumped to **1.0.1** to match the release tag.

## [1.0.0] - 2026-12-13

First public release.

### Added

- **Six-stage delivery workflow** with a confirmation gate at the end of every stage: requirements → current process (AS-IS) → AI-native optimization (TO-BE) → code & test cases → software testing → publish & deliver.
- **`references/` — six method documents** (~21k characters), loaded progressively:
  - `interview-design.md` — four-step interview funnel, fake-requirement identification (cost / scenario / value), implementation-claim rewriting
  - `requirement-mining.md` — questioning toolkit and output templates
  - `ai-native-principles.md` — AI-native process optimization principles and anti-patterns
  - `ui-control-selection.md` — control selection, value-flow-back discipline, runtime-channel check, coding self-check list
  - `test-case-template.md` — five-layer test system, tiered UAT checklist, defect record template
  - `release-checklist.md` — release checklist and delivery doc pack template
- **Prompt editions split by runtime capability:**
  - `prompts/doubao-prompt.md`, `prompts/qwen-prompt.md` — chat-environment editions. The AI returns complete code plus run commands; you execute them and paste results back. Delivery artefacts are carried in documents and tables.
  - `prompts/local-agent-prompt.md` — local-execution edition, for agents that write to disk and run tests themselves but have no skills directory.
- **Compatibility matrix and per-tool import instructions** covering WorkBuddy, Claude Code, GitHub Copilot, Trae, Cursor and Codex CLI (skills-capable), plus Doubao, Qwen Office and ChatGPT (prompt-only).
- Trae-specific import guidance: upload a zip or copy into `.trae/skills/`; the three-field Create Skill form drops all six reference files.
- Note on shared skill directories: `~/.claude/skills/` is read by both Claude Code and GitHub Copilot; `.agents/skills/` is the cross-tool open-standard directory read by Copilot, Trae and Codex.

### Notes

- The prompt editions carry roughly 12% of the method. They exist for environments with no skills directory — installing the folder is always the higher-fidelity path.
- Licensed under MIT.
