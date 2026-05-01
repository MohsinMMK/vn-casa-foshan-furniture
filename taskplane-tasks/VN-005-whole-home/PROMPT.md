## Mission
Build the Whole-Home Solutions landing pages: Villa Furnishing (luxury, $150K+) and Apartment Furnishing (compact, $15K–$35K). Each page must feel like a bespoke service offering, not a product list. Include a budget estimator widget to pre-qualify leads.

## Dependencies
- **Task:** VN-004 (Collections data model and card components)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/app/solutions/villa/page.tsx`
- `web/src/app/solutions/apartment/page.tsx`
- `web/src/components/solutions/SolutionHero.tsx`
- `web/src/components/solutions/BudgetEstimator.tsx`
- `web/src/components/solutions/RoomBreakdown.tsx`
- `web/src/components/solutions/ProcessTimeline.tsx`
- `web/src/app/solutions/page.tsx` (overview)

## Step 1: Solutions Overview Page
- [ ] Hero section comparing Villa vs Apartment offerings
- [ ] Two large cards side-by-side (desktop) / stacked (mobile)
- [ ] Each card: lifestyle image, headline, budget range, key stats
- [ ] Link to individual solution pages

## Step 2: Villa Furnishing Page
- [ ] Cinematic hero with luxury villa lifestyle imagery
- [ ] Headline: "Villa Furnishing" in display-lg
- [ ] Subtext: "Complete furnishing for 400sqm+ estates. Budgets from $150,000."
- [ ] Room-by-room breakdown: Living, Dining, Bedrooms, Study, Outdoor
- [ ] Featured materials: marble, solid wood, leather
- [ ] Case study highlight from portfolio
- [ ] Quote request CTA section

## Step 3: Apartment Furnishing Page
- [ ] Hero with compact luxury apartment imagery
- [ ] Headline: "Apartment Furnishing"
- [ ] Subtext: "Smart furnishing for compact to premium apartments. Budgets $15,000–$35,000."
- [ ] Space-optimized room breakdown
- [ ] Featured materials: engineered wood, fabric, multifunctional pieces
- [ ] Case study highlight
- [ ] Quote request CTA

## Step 4: Budget Estimator Widget
- [ ] Interactive form: square meters, room count, style preference
- [ ] Real-time estimate display with budget range
- [ ] Contextual notes: "This is an estimate. Final pricing depends on material selection."
- [ ] CTA to contact form with pre-filled data
- [ ] Styled as an elevated card with surface-elevated background

## Step 5: Process Timeline
- [ ] Visual timeline of the VN CASA process
- [ ] Steps: Consultation → Curation → Factory Visit (optional) → Production → QC → Shipping → Installation
- [ ] Each step with icon, title, brief description
- [ ] Connect with subtle vertical line

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Test budget estimator calculations
- [ ] Verify responsive layout for both pages
- [ ] Verify all CTAs link to contact page

## Do NOT
- Do not show exact pricing tables (estimates only)
- Do not make the budget estimator feel like a calculator — it should feel like concierge service

## Must Update
- Create solutions components and pages

## Check If Affected
- `web/src/components/ui/Card.tsx`
- `web/src/components/ui/Input.tsx`
- `web/src/components/ui/Button.tsx`

## Git Commit Convention
- Prefix: `[VN-005]`

## Amendments
---
