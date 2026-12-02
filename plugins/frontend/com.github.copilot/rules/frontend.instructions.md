---
description: Shared frontend implementation and visual defaults.
applyTo: "**/*.svelte,**/*.css,**/*.scss,**/*.html"
---

- Preserve the project's established design system and component architecture.
- Reuse semantic tokens for color, spacing, typography, and shared visual values; do not create speculative token catalogs.
- For new visual work, prefer restrained palettes and intentional hierarchy over generic rows of cards.
- Do not introduce purple/indigo accents, gradients, or decorative slogans unless the task or established brand requires them.
- Prefer one to three cohesive type families; do not choose Arial or Inter by default for a new visual identity.
- Use semantic controls, visible keyboard focus, readable contrast, and content-driven responsive layouts.
- Handle loading, empty, error, and pending states honestly. A failed request is not an empty success.
- Keep state near its owner and credentials on the server. Never share user-specific mutable state through server module singletons.
- Prefer CSS for visual effects and respect reduced motion.
- Do not introduce a UI library, state framework, or service worker incidentally.
- Use actual browser rendering when available for visual validation; a build does not prove a layout looks correct.
