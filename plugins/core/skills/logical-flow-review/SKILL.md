---
name: logical-flow-review
description: Trace a change end to end for regressions without creating or running tests. Use when asked for a logical-flow review, reasoning-only validation, or preservation of existing behavior.
---

# Logical Flow Review

Review the requested behavior, not an imagined redesign. Default to read-only work.

1. Establish the diff, intended outcome, and caller-visible behavior that must remain unchanged.
2. Read the actual entry point and trace inputs through validation, transformations, state changes, dependencies, and output.
3. Check every changed branch, consequential boundary, error path, cancellation path, and external side effect.
4. Compare old and new behavior for existing callers. Follow configuration and serialization changes to their consumers.
5. Separate a demonstrated defect from an assumption requiring runtime evidence.
6. Report actionable findings with file locations, triggering conditions, and consequences. Do not manufacture findings.

Do not create tests, execute tests, deploy, or modify files during this review unless separately requested. If more evidence is unavailable, state the gap rather than guessing.

Example: When a fallback endpoint changes, trace how it is selected, how requests are formed, and how failures surface. Do not conclude that requests work merely because the new URL parses.

Finish with findings ordered by impact, a short flow summary, and unverified assumptions. Say "logical review" rather than "tests passed." Absence of a discovered defect is not proof of no regression.
