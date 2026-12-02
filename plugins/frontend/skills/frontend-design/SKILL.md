---
name: frontend-design
description: Design or refine frontend interfaces with distinctive typography, restrained color, intentional hierarchy, responsive layouts, and accessible interactions. Framework independent.
---

# Frontend Design

Adapted from the portable design workflow in the personal RSS-reader project. Keep product-specific layouts out of this skill.

## Establish intent

Read project instructions, existing styles, shared components, and supplied references. Identify the primary task and actual content shapes. Reuse an established visual system; resolve consequential ambiguity before introducing a new direction.

## Build hierarchy, not decoration

- Give primary content a focal point. Use intentional differences in scale, whitespace, and emphasis.
- Avoid default rows of identical cards, excessive panel nesting, and borders around everything.
- Repetition is appropriate for comparison, tables, and predictable forms. Do not sacrifice usability for asymmetry.
- Use realistic content, including long titles and missing images. Do not invent product features or metrics to fill space.
- Keep navigation conventions and DOM order logical.

## Use a small visual system

- Inspect tokens before adding new ones. Use semantic CSS custom properties for colors, spacing, typography, widths, and reusable treatments.
- Structural values such as zero, auto, percentages, and layout fractions do not need artificial tokens.
- For new designs, start with light/dark neutrals and one to three accents. Avoid purple/indigo accents and gradients unless explicitly required.
- Use one to three cohesive type families; do not default to Arial or Inter for a new identity. Preserve existing branding and suitable fallbacks.
- Prioritize readable body text, comfortable line height, and bounded reading measures.
- Use concise functional interface copy. No decorative slogans, repeated-label explanations, fabricated claims, or testimonials.

## Design the real interaction

- Reflow from narrow to wide screens instead of shrinking desktop layouts.
- Support long content, text resizing, touch input, visible focus, and keyboard operation.
- Design loading, empty, error, pending, selected, and disabled states deliberately.
- Do not communicate meaning through color or hover alone.
- Prefer purposeful CSS motion with consistent timing and reduced-motion support.

Example: Replace nested article panels with a readable type hierarchy and spacing where that serves the content. Do not remove grouping that a comparison table actually needs.

Implement with the existing component system when implementation is requested. Check rendered narrow/wide layouts, realistic content, keyboard focus, contrast, and reduced motion when tooling permits. State which visual checks were actually performed; a build alone is not visual verification.

Use framework guidance for state, data loading, and server boundaries; do not introduce a CSS framework just to realize the visual treatment.
