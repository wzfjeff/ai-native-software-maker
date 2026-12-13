# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
