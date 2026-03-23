# Repo Analysis Checklist

Use this checklist when inspecting the external repository and the current project before proposing migration work.

## Current Project
- Detect primary language, framework, package manager, and runtime assumptions.
- Identify entry points, module boundaries, and any existing implementation that overlaps with the requested feature.
- Note naming conventions, error-handling style, logging style, and dependency patterns.

## External Repository
- Identify the smallest file set that implements the requested feature.
- Trace the public entry point, internal helpers, configuration, and side effects.
- Separate core behavior from demos, CLI wrappers, tests, benchmarks, and repo-specific infrastructure.

## Mapping Questions
- What local module should own the migrated behavior?
- Which external abstractions can map directly, and which must be rewritten?
- Which assumptions from the external repo do not hold locally?
- What can be replaced with existing project utilities?
