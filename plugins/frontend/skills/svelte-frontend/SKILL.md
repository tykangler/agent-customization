---
name: svelte-frontend
description: Implement Svelte/SvelteKit components, routes, forms, and data flows with local state, shared UI boundaries, token-based CSS, and explicit server/client ownership.
---

# Svelte Frontend Engineering

Adapted from the portable Svelte workflow in the personal RSS-reader project.

## Inspect and follow the installed stack

Read instructions, manifests, routes, component APIs, tokens, and data modules first. Use APIs appropriate to the installed Svelte/SvelteKit versions. Do not introduce framework upgrades, stores, primitive libraries, or CSS frameworks incidentally.

## Own state deliberately

- Prefer local state, props, and explicit callbacks. Lift shared state only to its nearest common owner.
- Use context or global state only for a demonstrated cross-tree requirement.
- Never place request-specific or user-specific mutable state in server module singletons.
- Prefer derived values over effects that synchronize duplicate state. Clean up actual external subscriptions.
- Use URL state for shareable filters, sorting, and navigation when appropriate.

## Respect server and component boundaries

- Prefer appropriate load functions over mount-time fetch waterfalls.
- Keep credentials and privileged work server-only. Returned page data is client-visible.
- Follow existing form-action, navigation, invalidation, redirect, and error patterns.
- Preserve SSR compatibility and avoid nondeterministic initial rendering.
- Validate at the server boundary. Treat external HTML as untrusted.
- Use the existing shared component layer rather than importing raw primitives throughout features.
- When Bits UI is already the foundation, preserve the direction feature -> shared wrapper -> primitive. Do not impose Bits UI on an established alternative.
- Keep keyboard behavior, focus management, semantic controls, and accessible names intact.

## Implement presentation robustly

- Reuse semantic tokens, scoped low-specificity styles, and Grid/Flexbox.
- Inherit typography and foreground where appropriate; leave children transparent to reveal parent backgrounds.
- Avoid fixed heights for variable content and invalid custom-property media-query conditions.
- Model loading, empty, error, pending, and rollback states explicitly. Failed requests are not empty successes.
- Support long text, resizing, mobile input, and reduced motion.

## PWA only when requested

Inspect the manifest, service worker, deployment path, and cache policy. Define honest offline behavior, update handling, and storage limits. Do not indiscriminately cache private responses; scope intentional private storage by user and clear it on sign-out.

Example: A filter that should survive a shared link belongs in URL state, not solely in an application-global store. A per-user server result must not live in a shared module singleton.

Run existing narrow Svelte/type/lint checks when authorized. Add automated tests only for changed business logic. For UI work, verify actual rendering and interaction where possible; distinguish build success from browser, accessibility, installation, or offline verification.
