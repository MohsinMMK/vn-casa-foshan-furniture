## Mission
Optimize the entire site for Core Web Vitals, SEO, accessibility, and cross-browser compatibility. Add analytics, structured data, and monitoring. This is the final quality gate before launch.

## Dependencies
- **Task:** VN-003 (Home page)
- **Task:** VN-005 (Solutions pages)
- **Task:** VN-007 (Contact page)
- **Task:** VN-008 (AI Concierge)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/app/sitemap.ts`
- `web/src/app/robots.ts`
- `web/src/app/metadata.ts`
- `web/src/components/seo/StructuredData.tsx`
- `web/src/lib/analytics.ts`
- `web/next.config.js`

## Step 1: Core Web Vitals Optimization
- [ ] Audit Largest Contentful Paint — optimize hero images, preload critical fonts
- [ ] Audit Cumulative Layout Shift — ensure images have explicit dimensions, fonts have fallback
- [ ] Audit First Input Delay / Interaction to Next Paint — minimize JS on critical path
- [ ] Implement next/font for Cormorant Garamond and Inter with display=swap
- [ ] Configure image sizes and priority loading for above-fold images
- [ ] Add resource hints: preconnect to Sanity CDN, image domains

## Step 2: SEO Implementation
- [ ] Generate dynamic sitemap.ts with all routes
- [ ] Create robots.ts with proper crawl rules
- [ ] Add OpenGraph metadata per page (title, description, image)
- [ ] Add Twitter Card metadata
- [ ] Canonical URLs for all pages
- [ ] Semantic HTML audit: proper heading hierarchy, nav landmarks, main/aside

## Step 3: Structured Data
- [ ] Organization schema for VN CASA
- [ ] LocalBusiness schema with Foshan address
- [ ] Product schema for collection items
- [ ] FAQ schema for common questions
- [ ] BreadcrumbList schema for navigation
- [ ] Inject structured data via JSON-LD in layout

## Step 4: Accessibility Audit
- [ ] Keyboard navigation test for all interactive elements
- [ ] Focus indicators visible and styled per DESIGN.md
- [ ] Alt text for all images (descriptive, not decorative)
- [ ] ARIA labels for icon-only buttons and navigation
- [ ] Color contrast verification (WCAG AA minimum)
- [ ] Reduced motion support: respect prefers-reduced-motion
- [ ] Screen reader test for chat widget

## Step 5: Analytics & Monitoring
- [ ] Add GA4 tracking script (environment-configured)
- [ ] Add Hotjar or Microsoft Clarity for heatmaps
- [ ] Track key events: form submission, WhatsApp click, chat open, collection filter
- [ ] Create analytics utility with type-safe event tracking
- [ ] Configure Vercel Analytics (built-in)

## Step 6: Final Polish
- [ ] 404 page with brand styling
- [ ] Loading states for all async content
- [ ] Error boundaries for critical sections
- [ ] Favicon and app manifest
- [ ] Social share image (OpenGraph default)
- [ ] Final build audit: npm run build with no errors or warnings

## Testing & Verification
- [ ] Run `npm run build` successfully with zero warnings
- [ ] Lighthouse score: Performance ≥90, Accessibility ≥95, Best Practices ≥95, SEO ≥95
- [ ] Test on Chrome, Safari, Firefox, Edge
- [ ] Test on iOS Safari and Android Chrome
- [ ] Verify all analytics events fire correctly

## Do NOT
- Do not add analytics in development mode
- Do not block render with third-party scripts

## Must Update
- `web/src/app/layout.tsx` (metadata, scripts)
- `web/next.config.js`

## Check If Affected
- All page files
- All component files

## Git Commit Convention
- Prefix: `[VN-010]`

## Amendments
---
