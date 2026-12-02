---
name: hosting-handoff
description: Define a clean application-to-hosting deployment contract across repositories, including static output versus server runtime, proxy routing, and container ownership.
---

# Hosting Handoff

Keep application ownership and hosting ownership explicit. Do not assume all projects use the same proxy, runtime, or deployment tool.

1. Identify which repository builds the application and which owns deployment/proxy configuration.
2. Inspect the actual build adapter and output. Distinguish static files from a running Node/.NET/other server.
3. Specify artifact/image, build context, runtime command, listening port, public base path, required environment-variable names, health behavior, persistent storage, and dependencies.
4. Keep credentials and private runtime values out of source, static bundles, sample manifests, and reports.
5. Trace reverse-proxy routing, path rewriting, forwarded-header trust, caching, and application origin assumptions.
6. Update application build/runtime documentation in the application repo. Change hosting configuration only in its owning repo and only when requested.
7. Where Quadlet is already used, declare networks/volumes through its existing declarative pattern rather than creating unmanaged Podman resources.
8. Use existing build/syntax checks when permitted. Do not add pipeline or infrastructure tests, deploy, restart services, or manipulate production data incidentally.

Example: A SvelteKit adapter-node build is a server, not a directory of static assets to point Caddy's file_server at. Establish the runtime and proxy contract instead of copying its output into a static serve root.

Deliver the concrete handoff, changes made in each authorized repo, checks performed, and deployment actions still requiring approval.
