---
description: Safe boundaries for infrastructure and hosting changes.
applyTo: "**/*.bicep,**/*.bicepparam,**/*.container,**/*.network,**/*.volume,**/Caddyfile,**/Caddyfile.*"
---

- Establish the repository that owns deployment and hosting configuration before editing.
- Preserve existing functionality, network restrictions, identity permissions, and environment-specific configuration.
- Inspect the full consumer-to-resource path; a resource setting alone does not establish connectivity.
- Do not weaken network or identity controls simply to make access work.
- Never deploy, restart services, modify cloud resources, or alter production data merely to validate a change.
- Do not add automated infrastructure, pipeline, middleware, or authentication tests.
- Use existing static validation when authorized and distinguish it from deployed runtime verification.
- Never put credentials, private endpoints, tenant details, or machine-specific inventories into reusable examples.
