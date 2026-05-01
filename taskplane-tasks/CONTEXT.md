# Website Task Area — Context

## Current State
The VN CASA Foshan Furniture website redesign is in initialization. The project has a completed DESIGN.md luxury design system, GSD planning artifacts, and a fresh Next.js 15 + Tailwind CSS v4 scaffold in the `web/` directory.

## Domain
This area owns the entire Next.js App Router application:
- Frontend pages, components, layouts
- Design system implementation
- Animation and interaction layer
- AI concierge chat widget
- CMS integration (Sanity)

## File Scope
- `web/src/app/` — App Router pages
- `web/src/components/` — React components
- `web/src/lib/` — Utilities, hooks, types
- `web/public/` — Static assets
- `DESIGN.md` — Design system source of truth

## Standards
- Follow DESIGN.md tokens exactly (colors, typography, spacing, components)
- Use TypeScript strict mode
- Prefer Server Components; client components only when interactivity required
- Framer Motion for animations
- shadcn/ui for base primitives

## Next Task ID
VN-011
