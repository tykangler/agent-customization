---
description: Reusable C# conventions without imposing one project's architecture.
applyTo: "**/*.cs"
---

- Follow the installed SDK, language version, nullable settings, EditorConfig, and existing architecture.
- Prefer descriptive names. Avoid single-letter variables except in short lambdas.
- Prefer records for value-oriented data shapes where compatible with the project's serialization and persistence model.
- Do not add sealed by default; use it for an actual design requirement or established repository convention.
- Prefer file-scoped namespaces in projects already using them.
- Use explicit domain/request/response types rather than dynamic JSON for ordinary known data shapes.
- Keep I/O asynchronous end to end; propagate cancellation and dispose owned resources. Avoid blocking on tasks and unbounded fan-out.
- Preserve compatible dependency-injection lifetimes. Do not retain a scoped DbContext in a singleton or use one context concurrently.
- Avoid N+1 queries and unnecessary tracking. Keep multi-step writes atomic when the business contract requires it.
- Do not introduce generic repositories, mediator layers, base services, controllers, or a new endpoint framework without a demonstrated need.
- Preserve API contracts and meaningful errors. Log diagnostic context without credentials or private payloads.
- Keep new tests limited to business logic, not middleware, authentication, infrastructure, or pipelines.
