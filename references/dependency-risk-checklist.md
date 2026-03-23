# Dependency and Risk Checklist

Review these items before recommending or implementing a migration.

## Dependency Fit
- Can the feature be implemented with the target project's existing dependencies?
- If not, is a new dependency essential or just convenient?
- Does the dependency conflict with existing versions, runtime, packaging, or deployment constraints?

## Architecture Fit
- Does the external feature assume a different framework, lifecycle, storage model, or threading model?
- Does it rely on hidden infrastructure such as background workers, build steps, or generated artifacts?

## Risk Review
- Licensing risk
- Security exposure
- Performance regression risk
- Maintenance burden
- API or schema incompatibility

## Decision Guidance
- Recommend minimum viable extraction first.
- Prefer rewriting thin glue layers rather than importing foreign architecture.
- If blockers remain, state them explicitly with the missing prerequisite.
