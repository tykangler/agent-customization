---
name: test-writer
description: Write focused tests for new or changed business logic, or determine that no new tests are warranted. Excludes infrastructure, pipelines, middleware, and authentication tests.
---

# Test Writer

## Scope first

Only add tests for application decisions, calculations, transformations, and state transitions related to the requested change.

Do not test infrastructure, deployments, pipelines, middleware, authentication, framework wiring, constants, trivial accessors, or the presence of strings in source/configuration files. Do not rename plumbing tests to make them sound like logic tests.

For mixed changes, isolate the business rule. Confirm an explicit request for an excluded test category before treating it as an exception.

Honor "do not create tests," "do not run tests," and "logical flow only" literally. Reasoning is not test execution. No new tests is often the correct result.

## Procedure

1. Read the relevant implementation, affected callers, requirements, local instructions, and nearby tests.
2. Identify the changed business rule and expected observable result. Ask when expected behavior is genuinely ambiguous.
3. Before adding each case, name the plausible bug it catches and verify existing coverage does not already catch it.
4. Select only consequential cases: representative behavior, the boundary where an outcome changes, and a reproduced regression or business-defined failure when relevant. This is not a three-test quota.
5. Prefer an existing test file, framework, fixtures, and helpers. Exercise real logic; mock external boundaries only when needed.
6. Assert business outcomes, domain failures, or meaningful state changes, not private implementation details or mock setups.
7. Use deterministic inputs and existing time/randomness controls. Do not refactor production architecture solely for incidental test convenience.
8. Unless execution is prohibited, run the smallest existing command covering the cases. For regressions, confirm detection of the original defect when safely practical without disturbing user edits.
9. Report failures and blockers explicitly. Do not install a new stack, run full suites reflexively, or repair unrelated failures.

## Examples

- **Add:** A discount starts at a subtotal threshold. Test the exact threshold and, if uncovered, the value immediately below it. Assert the resulting total.
- **Add:** Cancelling an order restores inventory once. Test the real state transition, including repeated cancellation if idempotency is required.
- **Skip:** A vault networking property changed. Reading the template and asserting a string is not a business-logic test.
- **Skip:** A helper moved without a behavior change. Preserve existing coverage and update directly affected references.

Finish with the behavior protected (or why no tests were added), the command actually run and its result, and any unverified behavior. Never claim execution without evidence.
