---
description: Focused implementation and honest validation.
applyTo: "**"
---

- Inspect relevant implementation, callers, and local instructions before editing.
- Fix the requested behavior at its root. Preserve unrelated changes and existing behavior.
- Reuse existing helpers and patterns; avoid speculative abstractions and incidental rewrites.
- Use descriptive names, not compressed abbreviations or single-letter names outside small lambdas.
- Keep failures visible using the project's error-handling conventions. Do not mask failures with successful empty results.
- Respect requests for reasoning-only review or no test execution.
- Add tests only for changed business logic, not infrastructure, pipelines, middleware, or authentication. Surface a conflicting explicit request before treating it as an exception.
- Use existing targeted validation. Report what actually ran and what remains unverified.
- Use the active host's shell and paths. On Windows prefer PowerShell; do not silently execute Windows paths in WSL or Linux paths in PowerShell.
- Do not deploy, modify production data, install global customizations, or push changes without authorization.
