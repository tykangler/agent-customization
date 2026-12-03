---
name: dotnet-change
description: Implement a focused C#/.NET change with explicit data flow, safe asynchronous I/O, and compatible persistence and API behavior.
---

# .NET Change

1. Read local instructions, SDK settings, project files, EditorConfig, and the relevant feature. Identify the actual endpoint style and data-access approach.
2. Trace the business rule from its entry point to persistence, external calls, and response. Reuse the existing feature boundary instead of adding a new architecture layer.
3. Use meaningful types and names. Prefer records for suitable value shapes; do not impose them on tracked entities or incompatible serialization models. Never create partial classes; surface framework or generator requirements that conflict with this rule before proceeding. Do not default to sealed classes; require an explicit request or concrete language/framework constraint.
4. Keep I/O asynchronous, propagate cancellation, and dispose owned contexts, responses, streams, and transactions. Bound parallel work.
5. Check service lifetimes and DbContext ownership. Never share one context across concurrent operations or retain it in a singleton.
6. Use bounded queries and projections; avoid N+1 reads. Preserve query filters and ownership checks.
7. Make multi-step writes atomic when required. Retry only understood failures; never replay irreversible external side effects inside database retry delegates.
8. Preserve error/status contracts. Do not swallow failures, log secrets, or return successful empty values for unexpected exceptions.
9. If EF schema changes are requested, use existing migration tooling and include its generated migration and snapshot. Do not run migrations against a live database without authorization.
10. Run the smallest existing build/type checks and relevant business-logic tests when allowed. Do not add middleware, authentication, infrastructure, or pipeline tests.

For JSON and external APIs, never work directly with JsonDocument. Use System.Text.Json.JsonSerializer to deserialize into strongly typed models, not JsonElement, JsonNode, dynamic, or dictionaries standing in for known structures. Create or reuse a thin typed client over HttpClient for APIs with documented structures; return typed models and encapsulate HTTP and serialization details.

For domain and persistence models, represent known fields with explicit named properties and database columns. Do not replace known schemas with property bags, arbitrary name/value rows, or JSON blobs.

Example: A bulk list operation should load its related assignments in bounded queries rather than launch one query per item with Task.WhenAll on a shared context.

Keep repository-specific framework choices local: an existing FastEndpoints project is not a reason to migrate another project's minimal APIs.

Report the implemented behavior, compatibility implications, validation, and concrete limitations.
