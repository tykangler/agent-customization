---
name: contract-change
description: Carry an API or data-shape change through producers and consumers while preserving compatibility. Use for DTOs, JSON discriminators, generated schemas, client types, or configuration contracts.
---

# Contract Change

1. Identify the authoritative schema or model and its current serialized shape.
2. Trace producers, consumers, clients, persistence mappings, generated code, and documentation affected by the requested change.
3. Establish missing versus null semantics, casing, enum values, discriminators, defaults, and compatibility requirements.
4. Change the source of truth first. Use the repository's existing generator for derived artifacts; do not hand-edit generated files.
5. Update directly dependent call sites together. Preserve unrelated wire names and behavior.
6. Inspect stored-data and rolling-deployment compatibility. Do not silently switch data sources, destroy old data, or invent migration requirements.
7. Run the existing narrow build/type/schema checks if authorized. Add tests only for changed business logic, not binding, authentication, or plumbing.

Example: Adding a recurring resource type must keep its agreed JSON discriminator aligned between C# and TypeScript. Creating an unrelated endpoint does not fix a mismatched discriminator.

Report the changed contract, affected consumers, compatibility decision, validation performed, and any consumer that could not be inspected.
