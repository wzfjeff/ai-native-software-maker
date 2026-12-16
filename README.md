# AI-Native-Software-Maker

**Who it's for:** product managers and business people who can't code, but have a real process they want turned into working software.

**What it solves:** turns one vague sentence — "I want to build X" — into running, tested, shippable software.

**How to install:**

```bash
git clone https://github.com/zstech-labs/ai-native-software-maker.git
cp -r ai-native-software-maker ~/.workbuddy/skills/
```

Or upload this folder (or the release zip) as a skill in Doubao's **"New Work Task" mode** (新工作任务 → Skills → Upload skill), or paste `prompts/qwen-prompt.md` into Qwen Office. See [How to import](#how-to-import-into-an-ai-tool) for every supported tool.

> **You think, I do.** — an end-to-end AI-native software delivery skill.

## What it does

Turns a vague "I want to build X" or "my current process is a pain" into working, tested, delivered software. Core discipline: **no code until the requirements are complete, no code until the process is optimized**; first dig out the real needs, then optimize the process, and only then code, test, and release.

## Key features

- A six-stage delivery workflow with user confirmation at the end of every stage (staged confirmation)
- Careful interview design: a four-step interview funnel + fake-requirement identification (cost / scenario / value tests)
- Audience-specific interview strategies + a user persona that carries all the way to implementation: children, teenagers, non-technical adults, the elderly
- Control-selection discipline for non-technical users: pick the right native control or combination in the first version, don't make users hand-type structured data, don't expect users to name controls
- Value-flow-back discipline: valid initial values, display refreshes on selection, edit echoes original values, defaults don't fake a selected value; extracted into a pure logic module verified with behavior-level cases, not static assertions or waiting for user feedback
- Runtime-channel discipline: first check which control interactions the channel the user actually uses supports, then choose controls; build from basic components when the channel doesn't support them, don't keep swapping among sibling control forms; actually click through each control in that channel before delivery and write a "channel capability check table" to disk (with three-layer root causes and the discriminating signal)
- UAT tiered by technical background: technical users get root causes for repeat defects (symptom / cause / impact / regression evidence); non-technical users only check "everything is clickable and the flow completes," with no technical concepts like static version or cloud hosting used to explain or trade for a pass
- Requirements written in business semantics only: Stage 1 rewrites implementation claims like "text box" or "fill in this format" into business semantics, records the original wording and the reason into an "implementation-claim stripping record," and leaves the control form to Stage 4 for the AI to decide
- AI-native process optimization principles and anti-patterns
- Code and test cases written in sync, a five-layer test system (unit + coverage / lightweight integration / system / regression / UAT) + a comprehensive test-metrics report
- Stages 4–5 coded and tested automatically by the AI agent, with test scripts written to disk and repeatable; humans keep only the confirmation gates and UAT
- Stage 6 defaults to local delivery and generates an on-disk delivery doc pack (usage guide / deployment & environment / test report / requirement list archive)
- Borrows from international consulting firms' delivery methodology: staged confirmation gates, business use cases, requirements traceability matrix

## Directory structure

```
AI-Native-Software-Maker/
├── SKILL.md                     # Main workflow (skill entry point)
├── references/
│   ├── interview-design.md      # Interview design, fake-requirement identification, implementation-claim rewriting
│   ├── requirement-mining.md    # Questioning toolkit and output templates
│   ├── ai-native-principles.md  # AI-native process optimization principles
│   ├── ui-control-selection.md  # Control selection, value-flow-back, runtime-channel check, anti-patterns, coding self-check list
│   ├── test-case-template.md    # Test cases (incl. channel click-through specialty), tiered UAT checklist, defect record template
│   └── release-checklist.md     # Release checklist and delivery doc pack template
├── prompts/
│   ├── doubao-prompt.md         # Chat-environment edition — for Doubao's "New Chat" mode (新对话) / agents without skill upload (the "New Work Task" mode can upload the skill, see Method 2)
│   ├── qwen-prompt.md           # Chat-environment edition — paste into Qwen Office (no local execution assumed)
│   └── local-agent-prompt.md    # Local-execution edition — for agents that run code/tests but have no skills directory
└── README.md
```

## Six-stage workflow

| Stage | Goal | Output |
|------|------|--------|
| 1. Requirements | Interview to clarify real needs, drop fake needs, strip implementation claims | Requirement list (business semantics only) + success criteria + drop record + stripping record |
| 2. Current process | Restore the AS-IS | Current process + pain-point list |
| 3. AI-native optimization | Design the TO-BE process | New process + human-AI division + interaction-constraint list |
| 4. Code & test cases | Implement + write tests in sync + control & value-flow-back self-check + runtime-channel check and click-through | Code + test cases + channel check table |
| 5. Software testing | Auto-run tests + coverage gate + value-flow-back verification + channel click-through + tiered UAT + defect loop | Comprehensive test report (metrics + root causes) |
| 6. Publish & deliver | Local delivery (default) / deployment / online app | Release artifact + delivery doc pack (on disk) |

## Compatibility & triggers

Two delivery forms, chosen by what the tool can actually read. **If the tool can read a `SKILL.md` directory, install the folder — do not paste a prompt.** The folder loads progressively (`description` → `SKILL.md` → only the reference files actually referenced), so you keep all six reference documents instead of a condensed summary.

### Skills-capable tools — install the folder

| Tool | Install location | What to say to trigger it |
|------|------------------|---------------------------|
| **WorkBuddy** | Import the `.skill` bundle, or copy the folder to `~/.workbuddy/skills/` | "Build a small tool / optimize a process / hand this process to AI" |
| **Doubao — "New Work Task" mode** (新工作任务, desktop) | Switch to 新工作任务 → Skills → **Upload skill**; drag in the folder (or a zip) containing `SKILL.md` | Describe your business scenario in plain words |
| **Claude Code** | `~/.claude/skills/` (personal) or `.claude/skills/` (project) | Describe your business scenario in plain words |
| **GitHub Copilot** (VS Code) | Project: `.github/skills/`, `.claude/skills/`, `.agents/skills/`. Personal: `~/.copilot/skills/`, `~/.claude/skills/`, `~/.agents/skills/` | Describe your business scenario in plain words |
| **Trae** | Project: `.trae/skills/`. Global: `~/.trae-cn/skills`. Or upload the zip via Settings → Skills | Describe your business scenario in plain words |
| **Cursor** | `.cursor/skills/` | Describe your business scenario in plain words |
| **Codex CLI** | `.agents/skills/` | Describe your business scenario in plain words |

### Prompt-only tools — paste the text

These environments have no skills directory, and usually no way to touch your local filesystem. The workflow is therefore condensed into one pasteable file — roughly 12% the size of the full skill. It works, but the reference depth is gone.

| Tool | Paste this | What to say to trigger it |
|------|------------|---------------------------|
| **Doubao — "New Chat" mode** (新对话) / agents without skill upload | `prompts/doubao-prompt.md` into an agent's persona | Describe your business scenario in plain words |
| **Qwen Office** | `prompts/qwen-prompt.md` into an agent's persona | Describe your business scenario in plain words |
| **ChatGPT / GPTs / web agents** | `prompts/local-agent-prompt.md`, or `prompts/doubao-prompt.md` if the instructions field rejects long text | Describe your business scenario in plain words |

> Doubao's "New Work Task" mode (新工作任务) can upload the whole skill folder — use that instead of pasting. The prompt carries only about 12% of the method.

### One install, several tools

- `~/.claude/skills/` is read by **both** Claude Code and GitHub Copilot — install once, both pick it up.
- `.agents/skills/` is the cross-tool open-standard directory ([agentskills.io](https://agentskills.io)) read by Copilot, Trae and Codex. In Trae, enable the `.agents` skills directory switch first (Settings → Skills).

## How to import into an AI tool

> **Decide the delivery form first.** If the tool can read a `SKILL.md` directory (WorkBuddy, Doubao's "New Work Task" mode, Claude Code, Copilot, Trae, Cursor, Codex), install the whole folder or upload the skill — the prompt editions are not needed there, and they carry only about 12% of the method. Only for tools without a skills directory: `doubao-prompt.md` / `qwen-prompt.md` are **chat-environment editions** (the AI gives you complete code plus run commands, you execute them and paste results back), and `local-agent-prompt.md` is the **local-execution edition** for agents that write to disk and run tests on their own but have no skills mechanism.

### Method 1: import into WorkBuddy

1. Download this repo (or copy `SKILL.md` + the `references/` directory).
2. Put the whole folder into the skills directory: `~/.workbuddy/skills/` (the directory name must match the `name` in `SKILL.md`, i.e. `ai-native-software-maker`). Optional: also copy it to `~/workbuddy/skill/` for direct browsing in Finder.
3. Mention a scenario like "build a small tool / optimize a process / hand the process to AI" and the skill auto-triggers.

You can also import the `.skill` bundle with one click.

### Method 2: import into Doubao

**Doubao's "New Work Task" mode (新工作任务) supports uploading a skill package — prefer that**, because `SKILL.md` and all six `references/` files take effect together:

1. Open the Doubao desktop app and switch to the **新工作任务** ("New Work Task") mode (the standalone Doubao Work client opens in this mode).
2. Open the Skills entry → **+ Add** → **Upload skill**.
3. Drag in the whole `ai-native-software-maker` folder (or the release zip). The folder / archive must contain `SKILL.md`, and the top-level folder name must match `name` in `SKILL.md` (`ai-native-software-maker`).
4. In a task, type `/` or `@` to pick the skill, or just describe your business scenario.

Fall back to pasting the prompt only in Doubao's **"New Chat" mode** (新对话) — or when you don't want to upload the skill:

1. Open `prompts/doubao-prompt.md`.
2. Select all and copy its contents.
3. Create an agent in Doubao's 新对话 ("New Chat") mode and paste it into the "persona / prompt" field. This carries the main workflow only — reference depth is lost.

### Method 3: import into Qwen Office

1. Open `prompts/qwen-prompt.md`.
2. Select all and copy its contents.
3. Create an agent in Qwen Office (Tongyi Qianwen office suite) and paste it into the "persona / prompt" field.

### Method 4: import into any Skill-capable tool (Claude Code / Copilot / Cursor / Codex)

These tools read skills from a directory. Copy the whole folder into it — **the folder name must match `name` in `SKILL.md`** (i.e. `ai-native-software-maker`), otherwise the tool silently refuses to load it:

```bash
# Claude Code (personal) — this location is also read by GitHub Copilot
cp -r ai-native-software-maker ~/.claude/skills/

# GitHub Copilot (project level, shared with the team)
mkdir -p .github/skills && cp -r ai-native-software-maker .github/skills/

# Cursor (project level)
mkdir -p .cursor/skills && cp -r ai-native-software-maker .cursor/skills/

# Codex CLI / any agent reading the open .agents directory (project level)
mkdir -p .agents/skills && cp -r ai-native-software-maker .agents/skills/
```

Follows the [Agent Skills](https://agentskills.io) open standard, so any tool that reads `SKILL.md` + `references/` works the same way.

### Method 5: import into Trae

Trae offers three import paths, and **they are not equivalent**:

1. **Upload a zip (recommended).** Settings → Skills → Create → upload a zip of this folder. Trae unpacks the whole directory, so `references/` survives. Build the zip yourself:
   ```bash
   zip -r ai-native-software-maker.zip ai-native-software-maker
   ```
2. **Copy into the skills directory.** Project: `.trae/skills/`; global: `~/.trae-cn/skills` (Windows: `%userprofile%/.trae-cn/skills`).
3. **Avoid the three-field form.** Trae's Create Skill panel only accepts name / description / instructions. Pasting `SKILL.md` there silently drops all six reference files, leaving a great workflow with none of its supporting method.

## Upload to GitHub

```bash
git init
git add .
git commit -m "feat: AI-Native-Software-Maker skill"
git branch -M main
git remote add origin <your repo URL>
git push -u origin main
```

## Changelog

Current version: **v1.0.3**. See [CHANGELOG.md](CHANGELOG.md) for what each release contains.

## License

MIT

## Privacy

This skill collects no data and makes no network requests. See [PRIVACY.md](PRIVACY.md).
