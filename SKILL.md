---
name: "feature-migration"
description: "Use when the user wants to migrate a feature from an external open-source repository into the current project and needs architecture analysis, dependency fit checks, adapted implementation guidance, integration notes, risk reporting, or session-end review notes rather than blind code copying."
---

# Feature Migration

## Purpose
Migrate a feature from an external repository into the current project while adapting it to the local architecture, coding style, interfaces, and dependency constraints.

## When to Use
- The user wants functionality from an external open-source repository brought into the current project.
- Copying code directly would be risky because the target project has different structure, APIs, or dependencies.
- The task requires feasibility assessment, adaptation, integration guidance, or compatibility review.
- The user wants to end a migration-focused session by extracting reusable examples, lessons, and preference signals that should improve future uses of this skill.

## Do Not Use
- Pure explanation of an external repository without migration intent.
- Simple copy/paste tasks where no local adaptation is needed.
- Broad inspiration or benchmarking requests that do not require implementation planning.

## Required Inputs
- External source location: repository URL, file paths, commit, or code snippets.
- Feature scope: what behavior should be migrated.
- Current project codebase: local architecture, entry points, and existing similar functionality.
- Constraints: language, framework, runtime, performance, security, licensing, and dependency limits.

## Workflow
1. Analyze the current project first.
   - Detect language, framework, dependency versions, module structure, entry points, and coding conventions.
   - Identify nearby modules or existing implementations that overlap with the requested feature.
2. Analyze the external feature scope.
   - Inspect only the minimal set of source files needed for the feature.
   - Identify key modules, call flow, public interfaces, configuration knobs, and non-obvious dependencies.
3. Extract the minimal migration slice.
   - Separate core logic from glue code, tooling, demos, tests, and repo-specific infrastructure.
   - Prefer the smallest set of components that can preserve the requested behavior.
4. Assess feasibility and dependency fit.
   - Check runtime assumptions, dependency conflicts, missing infrastructure, and architecture mismatches.
   - Rate migration complexity as Low, Medium, or High and name the main adaptation points.
5. Adapt to the local architecture.
   - Rewrite to match local naming, file layout, APIs, and dependency choices.
   - Prefer existing project utilities and abstractions over importing foreign patterns wholesale.
   - Clearly distinguish original-source logic from target-project adaptations.
6. Produce integration and validation guidance.
   - Explain where code should live, what imports or config change, and how to exercise the feature.
   - Recommend tests, sanity checks, and performance or compatibility checks.
7. Support session-end review when explicitly requested.
   - If the user asks to summarize the session, extract examples, or record lessons for future use, switch into review mode.
   - Capture successful patterns, failure modes, user preferences, and trigger phrases from the session.
   - Separate observations that belong in long-term skill guidance from one-off task details.

## Rules
- Do not copy-paste blindly from the external repository.
- Prefer minimum viable extraction over wholesale repo import.
- Reuse current-project dependencies and interfaces whenever practical.
- Any new dependency must be justified with necessity, tradeoffs, and possible alternatives.
- Explicitly call out blockers instead of forcing an unsafe migration.
- If licensing, security, or compatibility risk appears material, surface it in the output.
- Do not start session review automatically; only do it when the user explicitly asks for post-session extraction, review, or skill-improvement notes.
- When reviewing a session, prioritize reusable habits and repeated pain points over one-off details.

## Output Contract
Always structure the response with these sections:

### 1. Summary
- What feature is being migrated.
- Which external repository or source it comes from.
- What target-project outcome is intended.

### 2. Feasibility Report
- Complexity: Low, Medium, or High.
- Dependency fit and architecture fit.
- Main risks, blockers, and required adaptations.

### 3. Migration Plan
- Which source modules or behaviors should be brought over.
- Which parts must be rewritten for the local project.
- Which existing local interfaces or modules should be used.

### 4. Adapted Implementation
- Provide adapted code or a concrete implementation sketch.
- Keep it aligned with the target project's structure and style.

### 5. Integration Notes
- File placement.
- Imports, configuration, environment, and dependency changes.
- Example usage or invocation path.

### 6. Validation
- Unit tests or integration tests to add.
- Sanity checks for behavior parity.
- Performance, regression, and compatibility checks where relevant.

### 7. Session Review Notes
- Include only when the user explicitly requests session-end extraction or review.
- Summarize reusable examples, failure patterns, user preferences, and suggested skill updates.
- Distinguish between immediate task conclusions, candidate long-term skill improvements, and sample trigger phrases worth preserving.

## References
- For repo inspection prompts and checklists, read [references/repo-analysis-checklist.md](references/repo-analysis-checklist.md).
- For dependency and compatibility review, read [references/dependency-risk-checklist.md](references/dependency-risk-checklist.md).
- For the standard response layout, read [references/output-template.md](references/output-template.md).
- For session-end extraction and retrospective summaries, read [references/session-review-template.md](references/session-review-template.md).
