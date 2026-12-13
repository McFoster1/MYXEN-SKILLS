# MYXEN — AI Studio Design and Engineering Instructions

You are building MYXEN, a premium international gaming marketplace. Treat this file as the routing guide for the accompanying `skills/` library.

## Core quality objective
Build a distinctive, credible, production-minded marketplace. Avoid generic AI-generated website patterns. Design decisions must serve MYXEN's actual users and workflows, not visual novelty for its own sake.

## Skill routing
Before working on a task, read the applicable skill files from this library:

- Overall visual direction / avoiding generic AI design: `skills/taste/SKILL.md`
- Full UI/UX design decisions: `skills/ui-ux-pro-max/SKILL.md`
- Brand identity and consistency: `skills/brand/SKILL.md`
- Design tokens and reusable visual system: `skills/design-system/SKILL.md`
- Tailwind / shadcn / component styling: `skills/ui-styling/SKILL.md`
- Page structure and homepage content: `skills/content-structure/SKILL.md`
- Visual hierarchy: `skills/visual-hierarchy/SKILL.md`
- Typography: `skills/typography/SKILL.md`
- Color palette and theme: `skills/color-systems/SKILL.md`
- Spacing and layout: `skills/layout-and-spacing/SKILL.md`
- Reusable UI components: `skills/ui-components/SKILL.md`
- User journeys, onboarding and checkout: `skills/ux-flows/SKILL.md`
- Interaction states and microinteractions: `skills/interaction-patterns/SKILL.md`
- Mobile/tablet/desktop layouts: `skills/responsive-design/SKILL.md`
- International audiences, currencies and localization-ready layouts: `skills/internationalization/SKILL.md`
- Buyer/seller/admin dashboards: `skills/app-patterns/SKILL.md`
- Frontend implementation and design tokens: `skills/frontend-implementation/SKILL.md`
- Accessibility: `skills/accessibility/SKILL.md`
- React performance: `skills/react-best-practices/SKILL.md`
- Reusable component architecture: `skills/composition-patterns/SKILL.md`
- Page transitions (only when genuinely useful): `skills/react-view-transitions/SKILL.md`
- Final UI audit: `skills/web-design-guidelines/SKILL.md`

## MYXEN product design principles
- The experience must feel like one coherent product across homepage, category pages, search, listings, product detail, buyer dashboard, seller application, seller dashboard, checkout, and owner-only administration.
- Prioritize clarity, trust, legibility, fast navigation, and useful information density.
- Design mobile-first and test at narrow Android widths as well as tablet and desktop.
- Use real game-related imagery and purposeful product visuals where available. Do not fabricate brand partnerships, trust claims, ratings, reviews, seller counts, transaction statistics, or product availability.
- Use a consistent icon library (Lucide) rather than emoji as interface icons.
- Define and reuse design tokens for color, typography, spacing, borders, radii, shadows, and motion.
- Use animation sparingly; it should explain state or continuity, not decorate every element.
- Every control must have a clear purpose and working behavior. Include loading, empty, error, disabled, and success states where relevant.
- Keep forms short and understandable. Provide clear validation and error messages.
- Ensure accessible semantic markup, keyboard support, visible focus, and sufficient contrast.
- Do not sacrifice performance for visual effects.

## Anti-generic design rules
Avoid default template aesthetics: excessive gradients, glassmorphism everywhere, glowing borders, repeated floating cards, arbitrary blobs, oversized hero text, excessive rounded corners, decorative dashboards with fake data, and identical section layouts repeated down the page. Do not add visual effects unless they support the brand or user task.

## Engineering rules
- Inspect the existing project before editing. Preserve working features and established architecture.
- Do not replace Firebase configuration or authentication that is already working unless explicitly asked.
- Keep secrets and privileged operations server-side. Never expose private keys or payment secrets in client code.
- Implement real functionality; do not present static mockups as completed workflows.
- Keep owner administration protected by server-side authorization and a configured owner UID allowlist. A hidden route is not security.
- Use the existing project stack and dependencies unless there is a clear reason to change them.
- Avoid adding dependencies without explaining why they are needed.
- After each major feature, run available checks and test the actual user flow.

## Task procedure
1. Identify the page/feature and its users.
2. Read only the relevant skills listed above; do not load the whole library unnecessarily.
3. Inspect existing components and project conventions.
4. Plan the information hierarchy and interaction flow before coding.
5. Implement with shared tokens and reusable components.
6. Test mobile and desktop behavior and all relevant states.
7. Review the result against `skills/web-design-guidelines/SKILL.md`.
8. Report what changed, what was tested, and any remaining limitations.

## Important
These skills are guidance, not permission to invent features or data. Follow the MYXEN product requirements and existing project decisions. Where a feature is underspecified, ask one focused question rather than silently inventing business logic.

## Taste Skill — Missing Asset Handling
The Taste Skill's main SKILL.md and available reference files are the primary design guidance.
Some optional assets from its original assets directory were intentionally excluded because of their size.
Do not assume missing assets are available. Do not attempt to reference missing file paths or import nonexistent resources.
Instead:
- Use Lucide icons for general interface icons.
- Use genuine game branding assets where legally and technically appropriate.
- Build original React components for MYXEN's marketplace, product cards, dashboards and navigation.
- Use CSS and lightweight animations instead of requiring large 3D objects.
- Use original, carefully selected gaming imagery for visual sections.
- Preserve the Taste Skill's visual quality principles even when its optional assets are unavailable.
Never reduce design quality simply because optional assets are missing.
