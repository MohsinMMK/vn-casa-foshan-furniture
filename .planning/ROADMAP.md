# VN CASA Website Redesign — Roadmap

## Milestone: v1.0 Luxury Redesign

---

### Phase 10: Foundation & Scaffolding
**Goal:** Project setup, design system implementation, base components
**Depends on:** None

- [ ] Initialize Next.js 15 project with App Router
- [ ] Configure Tailwind CSS v4 with DESIGN.md tokens
- [ ] Set up shadcn/ui with custom theme
- [ ] Install animation libraries (Framer Motion, GSAP)
- [ ] Set up project structure (app router, components, lib, types)
- [ ] Implement base components per DESIGN.md spec
- [ ] Set up linting, formatting, TypeScript strict mode
- [ ] Configure environment variables and deployment pipeline

### Phase 20: Static Pages & Layout
**Goal:** Navigation, layout shell, footer, and static content pages
**Depends on:** Phase 10

- [ ] Build responsive navigation with mobile hamburger
- [ ] Implement footer with contact info and site map
- [ ] Create page layout wrapper with smooth scroll
- [ ] Build About / VN CASA Advantage page
- [ ] Build Global Concierge (Contact) page with form
- [ ] Implement page transition animations

### Phase 30: Home Page & Hero Experience
**Goal:** Cinematic home page with hero, trust signals, and CTAs
**Depends on:** Phase 20

- [ ] Build hero section with video/image background
- [ ] Implement trust indicator bar (factories, projects, countries)
- [ ] Create featured collections preview section
- [ ] Build case study highlight carousel
- [ ] Implement scroll-triggered animations
- [ ] Add lead capture CTA sections

### Phase 40: Collections & Product Gallery
**Goal:** Filterable product gallery with style and room filters
**Depends on:** Phase 10

- [ ] Build product card component with hover states
- [ ] Implement filter sidebar/bar (style + room)
- [ ] Create collection grid with masonry option
- [ ] Build collection landing page template
- [ ] Add loading skeletons and empty states
- [ ] Implement image lazy loading and optimization

### Phase 50: Whole-Home Solutions
**Goal:** Villa and Apartment furnishing landing pages
**Depends on:** Phase 40

- [ ] Build Villa Furnishing landing page
- [ ] Build Apartment Furnishing landing page
- [ ] Create budget estimator widget
- [ ] Add room-by-room solution breakdowns
- [ ] Implement quote request flows

### Phase 60: Case Studies (Portfolio)
**Goal:** Visual project gallery with filtering
**Depends on:** Phase 30

- [ ] Build case study card component
- [ ] Implement masonry/grid gallery layout
- [ ] Add filter controls (project type, style)
- [ ] Create case study detail page template
- [ ] Add testimonial integration

### Phase 70: AI Concierge Agent
**Goal:** Integrated chatbot for lead qualification and support
**Depends on:** Phase 20

- [ ] Design chat widget UI per DESIGN.md
- [ ] Build conversational flow for furniture inquiry
- [ ] Implement knowledge base context (materials, budgets, logistics)
- [ ] Add lead qualification logic
- [ ] Integrate WhatsApp and email routing
- [ ] Implement chat history and persistence

### Phase 80: CMS Integration
**Goal:** Connect Sanity CMS for content management
**Depends on:** Phase 40, Phase 60

- [ ] Set up Sanity project and schemas
- [ ] Create schemas: Product, Collection, CaseStudy, Page
- [ ] Implement GROQ queries for all content types
- [ ] Set up real-time preview
- [ ] Configure image CDN and optimization
- [ ] Build admin documentation

### Phase 90: Performance & Polish
**Goal:** Optimization, testing, and final QA
**Depends on:** Phase 30, Phase 50, Phase 70

- [ ] Core Web Vitals optimization
- [ ] Image and video optimization audit
- [ ] Accessibility audit and remediation
- [ ] Cross-browser testing
- [ ] Mobile responsiveness audit
- [ ] SEO implementation (meta, structured data, sitemap)
- [ ] Analytics integration (GA4, Hotjar)

### Phase 100: Deployment & Launch
**Goal:** Production deployment and go-live
**Depends on:** Phase 90

- [ ] Configure Vercel production environment
- [ ] Set up custom domain (vnglobalfurniture.com)
- [ ] Configure SSL and security headers
- [ ] Set up monitoring and alerting
- [ ] Create launch checklist and rollback plan
- [ ] Deploy and verify all pages

---

## Backlog (Post-v1.0)
- E-commerce checkout flow
- 3D product viewer / AR integration
- Multi-language support (Chinese, Arabic)
- Customer portal for project tracking
- Factory partner microsite directory
- Advanced AI agent with image recognition
