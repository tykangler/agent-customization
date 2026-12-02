---
name: infrastructure-flow-review
description: Review infrastructure and configuration changes end to end for preserved connectivity and behavior, without adding tests or implicitly deploying.
---

# Infrastructure Flow Review

Perform a logical review, not a deployment. Do not add infrastructure, pipeline, middleware, or authentication tests.

1. Establish the desired property change, owning templates/modules, environment parameters, and functionality that must remain.
2. Trace resource declarations through module outputs, references, app settings, deployment ordering, and application consumers.
3. For connectivity, trace workload -> DNS -> route -> endpoint -> network policy/perimeter -> identity -> resource authorization. Each layer has separate requirements.
4. Check whether identities and assignments exist at the required time, references resolve to the intended resource, and environment-specific paths remain valid.
5. Compare old and new behavior. Do not open public access, broaden roles, or remove safeguards merely to eliminate an error.
6. Use existing syntax/compile validation only when authorized. If asked for logical review only, do not execute validation commands.
7. Document runtime checks still needed and the minimum safe rollout/rollback considerations. Do not deploy, restart, or change resources without permission.

Example: Changing a vault networking mode does not prove an application can retrieve secrets. Inspect the application's endpoint resolution, permitted network path, identity, and resource permissions as distinct links.

Report evidence, risks, and unverified assumptions. A syntactically valid template is not proof of deployed connectivity.
