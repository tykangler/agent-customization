---
description: Reusable C# conventions without imposing one project's architecture.
applyTo: "**/*.cs"
---

- Follow the installed SDK, language version, nullable settings, EditorConfig, and existing architecture.
- Use spaces, not tabs, with four spaces per indentation level and a maximum line length of 100 characters.
- Always use braces for control-flow blocks, including if/else, for/foreach, while/do, and similar scoped statements, even when the body contains only one statement.
- Prefer descriptive names. Avoid single-letter variables except in short lambdas.
- Prefer records for value-oriented data shapes where compatible with the project's serialization and persistence model.
- Never create partial classes. If a framework or code generator requires them, surface the conflict before proceeding rather than silently making an exception.
- Do not add sealed by default. Use it only when explicitly requested or required by a concrete language/framework constraint, not for speculative optimization or merely to match nearby classes.
- Prefer file-scoped namespaces in projects already using them.
- Never work directly with JsonDocument. Deserialize JSON into strongly typed models using System.Text.Json.JsonSerializer; do not substitute JsonElement, JsonNode, dynamic, or dictionaries for known structures.
- For HttpClient calls to APIs with documented response structures, create or reuse a thin typed client over HttpClient that returns strongly typed response models. Keep HTTP and serialization details inside that client.
- Model known data with explicit named properties and database columns, not property bags, arbitrary name/value rows, or JSON blobs in place of a known schema.
- Keep I/O asynchronous end to end; propagate cancellation and dispose owned resources. Avoid blocking on tasks and unbounded fan-out.
- Preserve compatible dependency-injection lifetimes. Do not retain a scoped DbContext in a singleton or use one context concurrently.
- Avoid N+1 queries and unnecessary tracking. Keep multi-step writes atomic when the business contract requires it.
- Do not introduce generic repositories, mediator layers, base services, controllers, or a new endpoint framework without a demonstrated need.
- Preserve API contracts and meaningful errors. Log diagnostic context without credentials or private payloads.
- Keep new tests limited to business logic, not middleware, authentication, infrastructure, or pipelines.
