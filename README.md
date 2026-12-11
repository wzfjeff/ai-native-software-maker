# AI-Native-Software-Maker

**Who it's for:** product managers and business people who can't code, but have a real process they want turned into working software.

**What it solves:** turns one vague sentence — "I want to build X" — into running, tested, shippable software.

**How to install:**

```bash
git clone https://github.com/wzfjeff/ai-native-software-maker.git
cp -r ai-native-software-maker ~/.workbuddy/skills/
```

Or paste `prompts/doubao-prompt.md` / `prompts/qwen-prompt.md` directly into Doubao / Qwen Office. See [How to import](#how-to-import-into-an-ai-tool) for every supported tool.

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
│   ├── doubao-prompt.md         # Chat-environment edition — paste into Doubao (no local execution assumed)
│   ├── qwen-prompt.md           # Chat-environment edition — paste into Qwen Office (no local execution assumed)
│   └── local-agent-prompt.md    # Local-execution edition — for agents that can run code/tests on disk (WorkBuddy, Claude Code)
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

| Tool | How to install | What to say to trigger it |
|------|----------------|---------------------------|
| **WorkBuddy** | Import the `.skill` bundle, or copy the folder to `~/.workbuddy/skills/` | "Build a small tool / optimize a process / hand this process to AI" |
| **Doubao** | Paste the full text of `prompts/doubao-prompt.md` into an agent's persona | Describe your business scenario in plain words |
| **Qwen Office** | Paste the full text of `prompts/qwen-prompt.md` into an agent's persona | Describe your business scenario in plain words |
| **Claude Code / Cursor** | Copy `SKILL.md` + `references/` into the tool's skills directory | Describe your business scenario in plain words |

## How to import into an AI tool

> Two prompt editions: `doubao-prompt.md` / `qwen-prompt.md` are **chat-environment editions** — the AI gives you full code plus run commands, you execute them. `local-agent-prompt.md` is the **local-execution edition** — for agents that can write to disk and run tests themselves (WorkBuddy, Claude Code). Pick the one that matches where you actually run.

### Method 1: import into WorkBuddy

1. Download this repo (or copy `SKILL.md` + the `references/` directory).
2. Put the whole folder into the skills directory: `~/.workbuddy/skills/` (the directory name must match the `name` in `SKILL.md`, i.e. `ai-native-software-maker`). Optional: also copy it to `~/workbuddy/skill/` for direct browsing in Finder.
3. Mention a scenario like "build a small tool / optimize a process / hand the process to AI" and the skill auto-triggers.

You can also import the `.skill` bundle with one click.

### Method 2: import into Doubao

1. Open `prompts/doubao-prompt.md`.
2. Select all and copy its contents.
3. Create an agent in Doubao and paste it into the "persona / prompt" field.

### Method 3: import into Qwen Office

1. Open `prompts/qwen-prompt.md`.
2. Select all and copy its contents.
3. Create an agent in Qwen Office (Tongyi Qianwen office suite) and paste it into the "persona / prompt" field.

### Method 4: import into Claude Code / Cursor / other Skill-supporting tools

These tools read skills from a `skills/` directory. Copy the whole folder into it (folder name must match `name` in `SKILL.md`, i.e. `ai-native-software-maker`):

```bash
# Claude Code (personal skills)
cp -r ai-native-software-maker ~/.claude/skills/

# Cursor (project-level skills)
mkdir -p .cursor/skills && cp -r ai-native-software-maker .cursor/skills/
```

Follows the Anthropic Skill spec, so any tool that reads `SKILL.md` + `references/` works the same way.

## Upload to GitHub

```bash
git init
git add .
git commit -m "feat: AI-Native-Software-Maker skill"
git branch -M main
git remote add origin <your repo URL>
git push -u origin main
```

## License

MIT
