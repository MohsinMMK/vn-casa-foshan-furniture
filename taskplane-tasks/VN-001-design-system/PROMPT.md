## Mission
Implement the complete VN CASA design system in the Next.js 15 project. Translate every token, component, and rule from DESIGN.md into working Tailwind CSS configuration, global styles, and reusable React components. This is the foundation everything else builds on.

## Dependencies
- **None**

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/tailwind.config.ts`
- `web/src/app/globals.css`
- `web/src/app/layout.tsx`
- `web/src/components/ui/` (create)
- `web/src/lib/design-tokens.ts`

## Step 1: Tailwind Config & Global Styles
- [ ] Update `tailwind.config.ts` with all DESIGN.md colors, fonts, spacing, border-radius tokens
- [ ] Configure Cormorant Garamond and Inter via next/font/google in layout.tsx
- [ ] Update `globals.css` with CSS variables mapping all DESIGN.md tokens
- [ ] Add smooth scroll, selection color, and base typography styles
- [ ] Ensure dark section support via CSS variables

## Step 2: Base UI Components
- [ ] Create `Button` component with primary, secondary, ghost variants per DESIGN.md
- [ ] Create `Card` component with light and dark variants
- [ ] Create `Input` component with focus states
- [ ] Create `Badge` component for style/room tags
- [ ] Create `Divider` component with optional bronze diamond accent
- [ ] All components use cn() utility and support className override

## Step 3: Design Token Utilities
- [ ] Create `design-tokens.ts` exporting typed token objects (colors, typography, spacing)
- [ ] Create `useDesignTokens` hook or static exports for programmatic access
- [ ] Ensure tokens map 1:1 to DESIGN.md YAML tokens

## Step 4: Layout Foundation
- [ ] Update `layout.tsx` with proper font loading, metadata, and global providers
- [ ] Add Framer Motion AnimatePresence wrapper for page transitions
- [ ] Create `Container` component with max-width 1440px and responsive padding
- [ ] Create `Section` component with configurable padding (section/section-sm)

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Verify all colors render correctly in a test page
- [ ] Verify typography hierarchy displays correctly
- [ ] Verify responsive spacing at all breakpoints

## Do NOT
- Do not deviate from DESIGN.md colors, fonts, or spacing
- Do not add drop shadows except the single card-hover shadow specified
- Do not use generic rounded corners — follow DESIGN.md rounded scale exactly

## Must Update
- `web/src/app/globals.css`
- `web/tailwind.config.ts`
- `web/src/app/layout.tsx`

## Check If Affected
- `web/src/app/page.tsx` (will be replaced later)

## Git Commit Convention
- Prefix: `[VN-001]`
- Example: `[VN-001] Add Tailwind config with DESIGN.md tokens`

## Amendments
---
