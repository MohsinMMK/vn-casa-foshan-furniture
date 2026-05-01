## Mission
Integrate Sanity Headless CMS to manage collections, case studies, and page content. Set up schemas, GROQ queries, and real-time preview so the VN CASA team can update content without developer involvement.

## Dependencies
- **Task:** VN-004 (Collections data structure defined)
- **Task:** VN-006 (Case studies data structure defined)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/sanity.config.ts`
- `web/src/sanity/` (schemas, queries, client)
- `web/src/lib/sanity/client.ts`
- `web/src/lib/sanity/queries.ts`
- `web/src/lib/sanity/image.ts`

## Step 1: Sanity Setup
- [ ] Install sanity dependencies: `npm install next-sanity @sanity/image-url @portabletext/react`
- [ ] Create Sanity project configuration
- [ ] Set up environment variables: SANITY_PROJECT_ID, SANITY_DATASET, SANITY_API_TOKEN
- [ ] Configure Sanity client with CDN and preview modes

## Step 2: Content Schemas
- [ ] Product schema: name, slug, style, room, images, description, materials, dimensions, featured
- [ ] Collection schema: name, slug, description, heroImage, style, products[]
- [ ] CaseStudy schema: title, slug, type, style, location, budget, sqm, images, description, testimonial, featured
- [ ] Page schema: title, slug, sections[] (for dynamic page builder in future)
- [ ] Category schema: Style (Minimalism, Eclectic, Light Luxury), Room (Living, Dining, Bedroom)

## Step 3: GROQ Queries
- [ ] Query: all products with filters (style, room)
- [ ] Query: product by slug
- [ ] Query: all case studies with filters
- [ ] Query: case study by slug
- [ ] Query: featured collections for home page
- [ ] Query: featured case studies for home page
- [ ] Query: navigation/menu items

## Step 4: Image Handling
- [ ] Create Sanity image URL builder utility
- [ ] Configure responsive image sizes per breakpoint
- [ ] Implement blur-up placeholder strategy
- [ ] Integrate with Next.js Image component

## Step 5: Preview Mode
- [ ] Set up Sanity preview mode route
- [ ] Create preview API route
- [ ] Add preview banner component
- [ ] Configure draft/published content switching

## Step 6: Data Migration
- [ ] Migrate mock product data to Sanity
- [ ] Migrate mock case study data to Sanity
- [ ] Create seed script for initial content
- [ ] Update components to fetch from Sanity instead of mock data

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Verify all GROQ queries return correct data
- [ ] Test preview mode
- [ ] Verify image optimization works

## Do NOT
- Do not delete mock data files until Sanity integration is fully verified
- Do not commit Sanity API tokens to git

## Must Update
- `web/.env.local` (add Sanity vars)
- `web/src/lib/sanity/` (create)
- Component data fetching layers

## Check If Affected
- `web/src/app/collections/page.tsx`
- `web/src/app/cases/page.tsx`
- `web/src/app/page.tsx`

## Git Commit Convention
- Prefix: `[VN-009]`

## Amendments
---
