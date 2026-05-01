## Mission
Build the Curated Collections gallery — a filterable product showcase organized by Style (Minimalism, Eclectic, Light Luxury) and Room (Living, Dining, Bedroom). This is the core catalog experience and must feel like browsing a luxury lookbook, not a generic e-commerce grid.

## Dependencies
- **Task:** VN-001 (Design system must exist)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/app/collections/page.tsx`
- `web/src/components/collections/FilterBar.tsx`
- `web/src/components/collections/ProductGrid.tsx`
- `web/src/components/collections/ProductCard.tsx`
- `web/src/components/collections/RoomFilter.tsx`
- `web/src/components/collections/StyleFilter.tsx`
- `web/src/lib/data/products.ts`

## Step 1: Product Data Layer
- [ ] Create `products.ts` with mock product data for all collections
- [ ] Include: id, name, style, room, image, description, materials
- [ ] At least 12 products covering all 3 styles × 3 rooms
- [ ] TypeScript interfaces for Product, Style, Room

## Step 2: Filter Bar
- [ ] Sticky filter bar below page header
- [ ] Style pills: All, Minimalism, Eclectic, Light Luxury
- [ ] Room pills: All, Living Room, Dining Room, Master Bedroom
- [ ] Active filter highlighted with badge/tag-style component
- [ ] Clear filters button
- [ ] Smooth filter transition animation

## Step 3: Product Card
- [ ] Image with aspect-ratio 4:5 (portrait, furniture-appropriate)
- [ ] Style tag (tag-style or badge) overlaid on image
- [ ] Product name in display-sm
- [ ] Room category in label typography
- [ ] Brief description in body-sm (2 lines max)
- [ ] Hover: image zoom 1.05x, card lift shadow per DESIGN.md
- [ ] Click-through to product detail (placeholder route)

## Step 4: Product Grid
- [ ] Responsive grid: 3 columns desktop, 2 tablet, 1 mobile
- [ ] Masonry-like feel with varying image heights (optional)
- [ ] Filter animation: items fade out/in with Framer Motion layout
- [ ] Empty state when no products match filters
- [ ] Loading skeletons

## Step 5: Collections Page
- [ ] Page header: "Curated Collections" in display-lg
- [ ] Subheader text about direct factory sourcing
- [ ] Compose FilterBar + ProductGrid
- [ ] SEO meta tags

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Test all filter combinations
- [ ] Verify responsive grid at all breakpoints
- [ ] Verify hover states match DESIGN.md

## Do NOT
- Do not add prices to product cards (lead-gen focus, not e-commerce)
- Do not use generic square aspect ratios — furniture needs portrait orientation

## Must Update
- Create collections components directory
- Create data directory

## Check If Affected
- `web/src/components/ui/Card.tsx`
- `web/src/components/ui/Badge.tsx`

## Git Commit Convention
- Prefix: `[VN-004]`

## Amendments
---
