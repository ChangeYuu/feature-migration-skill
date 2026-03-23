# feature-migration-skill

A Codex skill for migrating a feature from an external open-source repository into the current project with architecture-aware adaptation, dependency fit checks, integration guidance, and session-end review notes.

## What It Does

This skill helps Codex handle feature migration tasks in a disciplined way instead of blindly copying code from another repository.

It guides the agent to:
- analyze the current project first
- inspect the external repository and extract the minimal migration slice
- assess feasibility, dependency fit, and risks
- adapt the implementation to the local architecture
- provide integration notes and validation guidance
- optionally extract reusable lessons from a completed session

## Included Files

```text
feature-migration-skill/
©À©¤ SKILL.md
©À©¤ agents/
©¦  ©¸©¤ openai.yaml
©¸©¤ references/
   ©À©¤ dependency-risk-checklist.md
   ©À©¤ output-template.md
   ©À©¤ repo-analysis-checklist.md
   ©¸©¤ session-review-template.md
```

## Installation

Clone this repository and copy or link it into your Codex skills directory.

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

On Windows, use a junction instead of a symlink if needed.

Restart Codex after installation so the skill can be discovered.

## When to Use

Use this skill when:
- you want to bring a feature from an external repository into the current project
- direct copy-paste would be risky
- dependency conflicts or architecture adaptation need to be evaluated
- you want a migration plan, adapted implementation, and compatibility notes
- you want to review a completed migration session and capture reusable lessons

## Output Shape

The skill is designed to produce:
1. Summary
2. Feasibility Report
3. Migration Plan
4. Adapted Implementation
5. Integration Notes
6. Validation
7. Session Review Notes when explicitly requested

## Notes

- This skill favors minimum viable extraction over wholesale code import.
- It explicitly discourages blind copying.
- It treats risk reporting and compatibility assessment as first-class outputs.

## License

MIT
