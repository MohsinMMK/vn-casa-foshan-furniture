## Mission
Build the application shell: responsive navigation, footer, page layout wrapper, and smooth scroll infrastructure. This creates the frame that all pages live inside.

## Dependencies
- **Task:** VN-001 (Design system must be implemented)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/components/layout/Navbar.tsx`
- `web/src/components/layout/Footer.tsx`
- `web/src/components/layout/PageLayout.tsx`
- `web/src/components/layout/MobileMenu.tsx`
- `web/src/components/layout/Container.tsx`
- `web/src/components/layout/Section.tsx`
- `web/src/app/layout.tsx`

## Step 1: Navigation Bar
- [ ] Build fixed/sticky navbar with VN CASA logo (text-based: "VN CASA" in display-sm)
- [ ] Desktop nav links: Collections, Whole-Home Solutions, Case Studies, About, Contact
- [ ] Use label typography (12px uppercase, 0.08em tracking)
- [ ] Active state: bronze dot indicator below link
- [ ] Hover state: color shift to ink
- [ ] Scroll behavior: navbar background transitions from transparent to canvas with hairline border on scroll
- [ ] Mobile: hamburger icon, full-screen dark overlay menu

## Step 2: Mobile Menu
- [ ] Full-screen overlay in surface-dark (#1A1714)
- [ ] Large display typography for menu items
- [ ] Close button (X) top-right
- [ ] Smooth open/close animation with Framer Motion
- [ ] WhatsApp quick-contact CTA at bottom

## Step 3: Footer
- [ ] Dark background (surface-dark)
- [ ] Three-column layout: Brand/About, Quick Links, Contact
- [ ] Contact info: WhatsApp (+86 18138525284), Email (vnfurnitureshop@gmail.com)
- [ ] Social links placeholder
- [ ] Copyright line with subtle divider
- [ ] Use on-dark and on-dark-muted text colors

## Step 4: Page Layout Wrapper
- [ ] Create PageLayout component composing Navbar + main + Footer
- [ ] Add smooth scroll behavior (lenis or native)
- [ ] Integrate into app/layout.tsx
- [ ] Add page transition wrapper with AnimatePresence

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Test navbar at all breakpoints
- [ ] Test mobile menu open/close
- [ ] Verify footer renders correctly

## Do NOT
- Do not use generic nav styling — follow DESIGN.md nav-link and label specs exactly
- Do not add search functionality yet (phase 2)

## Must Update
- `web/src/app/layout.tsx`
- Create layout components directory

## Check If Affected
- `web/src/app/page.tsx`

## Git Commit Convention
- Prefix: `[VN-002]`

## Amendments
---
