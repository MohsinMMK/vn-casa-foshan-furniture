## Mission
Build the Case Studies (Portfolio) gallery showcasing completed global projects. This is the social proof engine — potential clients must see the scale and quality of work. Include filterable galleries, project detail views, and testimonial integration.

## Dependencies
- **Task:** VN-003 (Home page case study highlight component)
- **Task:** VN-004 (Product grid and card patterns)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/app/cases/page.tsx`
- `web/src/app/cases/[slug]/page.tsx`
- `web/src/components/cases/CaseGrid.tsx`
- `web/src/components/cases/CaseCard.tsx`
- `web/src/components/cases/CaseFilter.tsx`
- `web/src/components/cases/CaseDetail.tsx`
- `web/src/lib/data/cases.ts`

## Step 1: Case Study Data
- [ ] Create `cases.ts` with mock case study data
- [ ] Include: id, slug, title, type (Villa/Apartment/Commercial), style, location, budget, sqm, images, description, testimonial
- [ ] At least 6 case studies covering different types, styles, and locations
- [ ] TypeScript interfaces

## Step 2: Case Card
- [ ] Large format card with full-bleed hero image
- [ ] Gradient overlay from bottom for text
- [ ] Project title in display-sm
- [ ] Location + type tags
- [ ] Brief teaser text
- [ ] Hover: subtle zoom + overlay lightening
- [ ] Click to detail page

## Step 3: Case Grid & Filters
- [ ] Filter bar: All, Villa, Apartment, Commercial + style filters
- [ ] Masonry or asymmetric grid layout
- [ ] Large featured case + smaller supporting cases
- [ ] Scroll-triggered stagger animations
- [ ] Empty state

## Step 4: Case Detail Page
- [ ] Hero image with parallax
- [ ] Project stats bar: Location, Budget, Square Meters, Style, Rooms
- [ ] Long-form description with editorial typography
- [ ] Image gallery (scrollable or lightbox)
- [ ] Before/After comparison (if applicable)
- [ ] Client testimonial block with quote styling
- [ ] "Start Your Project" CTA at bottom
- [ ] Related cases section

## Step 5: Cases Index Page
- [ ] Page header: "Our Work" in display-lg
- [ ] Subtext about 100,000+ projects completed
- [ ] Compose filter + grid
- [ ] SEO meta per case study

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Test all filter combinations
- [ ] Verify case detail pages generate correctly
- [ ] Verify responsive images

## Do NOT
- Do not show exact client addresses or identifying details without placeholder markers
- Do not use placeholder text in testimonials — write realistic, compelling quotes

## Must Update
- Create cases components and data files

## Check If Affected
- `web/src/components/home/CaseStudyHighlight.tsx`

## Git Commit Convention
- Prefix: `[VN-006]`

## Amendments
---
