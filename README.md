# feature-migration-skill

A Codex skill for migrating a feature from an external repository into the current project with architecture-aware adaptation, dependency fit checks, integration guidance, and post-session review support.

## Overview

`feature-migration` is designed for cases where a user wants to reuse functionality from an external open-source repository, but the target project has different architecture, dependencies, conventions, or interfaces.

Instead of blindly copying code, this skill guides Codex to:
- inspect the current project first
- analyze the external implementation scope
- extract the minimum viable migration slice
- assess complexity, risks, and dependency fit
- adapt the implementation to the local project
- produce integration notes and validation guidance
- optionally review the finished session and extract reusable lessons

## Why This Skill Exists

Feature migration is often where agents make avoidable mistakes:
- copying too much code from the source repo
- bringing over unnecessary dependencies
- ignoring the target project's existing abstractions
- proposing implementation before understanding compatibility risks
- losing useful lessons from previous migration sessions

This skill turns feature migration into a repeatable workflow rather than an ad hoc code-transfer task.

## Highlights

- Architecture-aware migration rather than copy-paste
- Minimum viable extraction over whole-repo import
- Dependency and compatibility review built into the workflow
- Clear output contract for planning, implementation, and validation
- Optional session-end review mode for skill improvement and habit capture

## When To Use

Use this skill when:
- you want to bring a feature from an external repository into the current project
- direct copy-paste would be risky or noisy
- dependency conflicts or architecture mismatch need to be evaluated
- you want an adapted implementation plan, not just source-code explanation
- you want to review a completed migration session and preserve reusable lessons

Do not use this skill when:
- you only want a plain explanation of another repository
- no local adaptation is needed
- the task is only inspiration-gathering or high-level comparison

## What The Skill Produces

The skill is designed to produce these sections:
1. Summary
2. Feasibility Report
3. Migration Plan
4. Adapted Implementation
5. Integration Notes
6. Validation
7. Session Review Notes when explicitly requested

## Repository Layout

```text
feature-migration-skill/
|-- SKILL.md
|-- README.md
|-- LICENSE
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- dependency-risk-checklist.md
    |-- output-template.md
    |-- repo-analysis-checklist.md
    `-- session-review-template.md
```

## Installation

Clone this repository and install it into a Codex-discoverable skills directory.

### Option 1: Install into `~/.codex/skills`

```bash
git clone https://github.com/ChangeYuu/feature-migration-skill.git
cp -r feature-migration-skill ~/.codex/skills/feature-migration
```

### Option 2: Install into `~/.agents/skills`

```bash
git clone https://github.com/ChangeYuu/feature-migration-skill.git
ln -s "$(pwd)/feature-migration-skill" ~/.agents/skills/feature-migration
```

### Windows

Use a junction instead of a symlink when needed:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\feature-migration" "D:\path\to\feature-migration-skill"
```

Restart Codex after installation so the skill can be discovered.

## Example Triggers

These are good examples of requests that should trigger the skill:
- "Migrate this feature from repo A into our project."
- "Port the inference utility from this open-source repo into our backend."
- "Help me adapt this external implementation to our existing architecture."
- "Review this migration session and extract reusable lessons for next time."

## Notes For Maintenance

This repository is intended to be the source of truth for the installed skill.
If your local Codex skill directory points to this repo via symlink or junction, updating the repository updates the installed skill as well.

## License

MIT
