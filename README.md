# MYXEN Skill Library

This is a curated collection from the four ZIP archives supplied for the MYXEN project.

## Included skill groups

### Design direction and design systems
- `skills/taste/` — distinctive visual direction, anti-generic design guidance, section/layout/motion/copy references and supporting scripts.
- `skills/ui-ux-pro-max/` — UI/UX design intelligence and supporting searchable data/scripts.
- `skills/ui-styling/` — shadcn/ui, Radix and Tailwind styling guidance.
- `skills/design/` — broad design guidance.
- `skills/design-system/` — token and component-system guidance.
- `skills/brand/` — brand voice and visual consistency.

### Web UX and product design
- `skills/visual-hierarchy/`
- `skills/ux-flows/`
- `skills/ui-components/`
- `skills/typography/`
- `skills/responsive-design/`
- `skills/layout-and-spacing/`
- `skills/internationalization/`
- `skills/interaction-patterns/`
- `skills/frontend-implementation/`
- `skills/content-structure/`
- `skills/color-systems/`
- `skills/app-patterns/`
- `skills/accessibility/`

### Engineering and review
- `skills/react-best-practices/`
- `skills/composition-patterns/`
- `skills/react-view-transitions/`
- `skills/web-design-guidelines/`

## How to use with Google AI Studio

This is a reference library, not a guaranteed native skill installation. AI Studio Build mode may not automatically discover or execute `SKILL.md` files like a coding agent with native skill support.

1. Extract this ZIP.
2. Keep the skill folders in your project repository if your workflow allows it.
3. Add `MYXEN_AI_STUDIO_INSTRUCTIONS.md` to the project and paste its contents into the Build mode project instructions.
4. When asking AI Studio to work on a feature, tell it which relevant `SKILL.md` files to read first. If the workspace cannot access those files, attach/paste the specific files or their relevant sections.
5. Do not paste every skill into every prompt. Use the routing guide in `MYXEN_AI_STUDIO_INSTRUCTIONS.md`.

## Deliberately not included
Slides, banner-only workflows, React Native, Vercel CLI/deployment, Vercel cost optimization, and writing-guideline skills were excluded from the core library because they are not central to building the MYXEN web marketplace in Google AI Studio. They can be added later if the project needs them.
