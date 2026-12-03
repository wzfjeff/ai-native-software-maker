# Release checklist & delivery doc pack template

Used in Stage 6 "publish & deliver": pre-release checks, choosing the release method, post-release verification, and doc delivery. The default exit is local run (local delivery, no public internet).

## Pre-release checklist

| Category | Check item |
|----------|------------|
| Function | The core main flow runs through, no blocking defects |
| Interaction | Structurable data is all entered via controls, no "hand-type in a fixed format" text boxes; font size, tap area, defaults, and error messages fit the user persona; each control's "select → display → save" loop is verified with behavior-level cases; **every control has been clicked through in the channel the user actually uses** (against `ui-control-selection.md`'s self-check list) |
| Runtime channel | **The runtime-channel capability check table is on disk**; channel-unsupported components are built from basic components; unverifiable channels are stated in the delivery notes |
| Code | No obvious debug leftovers, hard-coded secrets, or TODO placeholders |
| Config | Secrets/paths use config or environment variables, no real sensitive info |
| Security | Don't leak internal org names, real place/road names, budgets, or local paths |
| Docs | The delivery doc pack is on disk (usage guide / deployment & environment / test report / requirement list archive), content consistent with the actual artifact |
| Requirements | The archived requirement list contains business semantics only; control and format claims are stripped and recorded |
| Backup | Version records exist; can roll back to the last working state |

## Choosing the release method

| Scenario | Method | Note |
|----------|--------|------|
| The user uses it on their own machine | Local run, give the start command | **Default exit**: local delivery, no public internet |
| Formal deployment needed | Package-deploy to the target environment | The target environment must be confirmed with the user first; no pre-assumed server / cloud / intranet |
| Share a link for others to access | Publish as an online app (via the "publish as app" capability) | Only when the user explicitly needs an online link |

## Post-release smoke verification

After release, walk at least the critical path once and confirm:

- The software starts / is accessible
- Core functions work
- The user can operate by following the usage guide
- The main flow is walked from a non-technical perspective, completable with no jargon or format knowledge
- Click through each control in the target runtime channel: open → select → UI updates immediately → reopen doesn't lose → edit echoes → saved data is correct (value-flow-back + channel smoke)
- The start command and test run command in the doc pack actually execute successfully

## Delivery doc pack (must be on disk, delivered with the release artifact)

Not just a paragraph in chat. Write at least these 4 files to disk, in the same directory as the release artifact (e.g. `docs/`); after code or process changes, update the docs before delivery.

| File | Audience | Must contain |
|------|----------|--------------|
| `Usage guide` | End user (non-technical by default) | What the software is for, how to start/access, core operation steps, common questions; **only says "click where, what happens," no explaining static version / cloud hosting / preview channel** |
| `Deployment & environment notes` | Ops / later maintainers | Environment and dependencies, config items, start command, test run command, backup and rollback |
| `Test report` | User / acceptor | The Stage 5 comprehensive test report (coverage, per-layer pass rates, defect statistics, residual issues, release recommendation) |
| `Requirement list archive` | User / acceptor | Requirement list (business semantics only), success criteria, requirements traceability matrix, fake-requirement drop record, implementation-claim stripping record |

### Usage guide template

```
## Usage guide
- What it is: one sentence on what the software does
- How to start/access: the specific command or link
- How to use: core operation steps
- Common questions:
  1. ...
  2. ...
```

### Deployment & environment notes template

```
## Deployment & environment notes
- Runtime environment:
- Dependencies and installation:
- Config items / environment variables:
- Start command:
- Test run command:
- Backup and rollback:
```

### Test report & requirement list

Directly archive the Stage 5 comprehensive test report, Stage 1's requirement list and traceability matrix, and the implementation-claim stripping record, keeping the original content — don't rewrite.

**On-disk verification**: before delivery, actually execute the start / test commands in the docs one by one and confirm the user can operate by following the guide; if the docs don't match the actual artifact, the gate is not passed.

**Gate**: the task is done only when the user confirms "it works and they know how to use it," and the delivery doc pack is on disk and consistent with the actual artifact.
