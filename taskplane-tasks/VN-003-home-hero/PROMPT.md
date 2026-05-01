## Mission
Build the cinematic Home page experience. This is the brand's first impression — a full-viewport hero with trust indicators, featured collection previews, case study highlights, and lead capture CTAs. Every element must feel like walking into a luxury showroom.

## Dependencies
- **Task:** VN-002 (Layout shell must exist)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/app/page.tsx`
- `web/src/components/home/HeroSection.tsx`
- `web/src/components/home/TrustBar.tsx`
- `web/src/components/home/FeaturedCollections.tsx`
- `web/src/components/home/CaseStudyHighlight.tsx`
- `web/src/components/home/CTASection.tsx`
- `web/public/hero/` (placeholder images)

## Step 1: Hero Section
- [ ] Full-viewport hero (100vh) with background image/video placeholder
- [ ] Dark overlay (overlay-dark) for text readability
- [ ] Headline: "Beautiful Living, Curated." using display-xl (88px desktop, 42px mobile)
- [ ] Subheadline in body-lg: "Direct from 160+ Foshan factories to homes across 100+ countries."
- [ ] Two CTAs: "Start Your Project" (button-primary) + "Explore Collections" (button-secondary)
- [ ] Scroll indicator (animated chevron) at bottom
- [ ] Parallax effect: background moves at 0.9x scroll speed
- [ ] Staggered text reveal animation on load (Framer Motion)

## Step 2: Trust Bar
- [ ] Horizontal bar below hero with three stats
- [ ] "160+ Cooperative Factories" / "100,000+ Home Projects" / "100+ Export Countries"
- [ ] Large number in display-sm + label text below
- [ ] Subtle hairline top/bottom borders
- [ ] Counter animation on scroll-into-view

## Step 3: Featured Collections Preview
- [ ] Section headline: "Curated Collections" in display-md
- [ ] Three collection cards: Minimalism, Eclectic, Light Luxury
- [ ] Use card-dark component with image + gradient overlay + text
- [ ] Each card links to collection filter page
- [ ] Scroll-triggered fade-up animation with stagger

## Step 4: Case Study Highlight
- [ ] Asymmetric editorial layout: large image left (60%), text right (40%)
- [ ] Featured case study: "Minimalist Large-Flat Villa"
- [ ] Stats: budget, square meters, rooms furnished
- [ ] Quote/testimonial from client
- [ ] "View Full Story" button-ghost CTA
- [ ] Reverse layout option for alternating sections

## Step 5: Lead Capture CTA Section
- [ ] Full-width section with canvas-warm background
- [ ] Headline: "Ready to Transform Your Space?"
- [ ] Subtext about factory-direct pricing and whole-home solutions
- [ ] Primary CTA: "Get Your Free Consultation" → links to Contact page
- [ ] Secondary CTA: "Browse Collections"

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Verify hero renders at all breakpoints
- [ ] Verify scroll animations trigger correctly
- [ ] Verify CTAs link to correct routes

## Do NOT
- Do not use low-quality placeholder images — use Unsplash premium furniture/lifestyle images
- Do not add auto-playing video with sound

## Must Update
- `web/src/app/page.tsx`

## Check If Affected
- `web/src/components/layout/Navbar.tsx` (scroll behavior coordination)

## Git Commit Convention
- Prefix: `[VN-003]`

## Amendments
---
