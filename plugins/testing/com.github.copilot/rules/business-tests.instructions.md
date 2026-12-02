---
description: Scope boundaries for adding or changing automated tests.
applyTo: "**"
---

- Only add tests protecting new or changed business decisions, calculations, transformations, and state transitions.
- Do not add infrastructure, pipeline, middleware, authentication, framework-wiring, source-text, constant, or trivial-accessor tests.
- No new tests is a valid result. Do not add tests just to accompany a diff or increase coverage.
- For mixed changes, test the business rule, not the surrounding plumbing.
- If explicitly asked for an excluded category, confirm whether that request intentionally overrides this preference.
- Honor requests not to create tests, not to run tests, or to perform logical review only.
- Prefer existing test files and tooling, a small number of consequential cases, and the smallest relevant execution command.
- Do not install a test stack, duplicate coverage, or repair unrelated failures to complete a narrow request.
