# VN CASA Website Redesign — Requirements

## Functional Requirements

### FR-001: Home Page (Hero Experience)
- Cinematic full-viewport hero with looping video or high-resolution image carousel
- Value proposition headline with display-xl typography
- Three trust indicators: "160+ Factories", "100,000+ Projects", "100+ Countries"
- Primary CTA: "Start Your Project" (button-primary)
- Secondary CTA: "Explore Collections" (button-secondary)
- Scroll indicator with subtle animation

### FR-002: Curated Collections
- Filterable product gallery by Style (Minimalism, Eclectic, Light Luxury)
- Secondary filter by Room (Living Room, Dining Room, Master Bedroom)
- Product cards with image, name, style tag, room category
- Hover state: image zoom + card lift shadow
- Click through to product detail (phase 2)

### FR-003: Whole-Home Solutions
- Two dedicated landing page templates:
  - **Villa Furnishing:** Targets $150K+ budgets, 400sqm+ spaces
  - **Apartment Furnishing:** Targets $15K–$35K budgets, compact spaces
- Budget estimator widget with room count and square meter inputs
- Case study highlights per solution type
- Quote request CTA per page

### FR-004: Case Studies (Portfolio)
- Visual masonry/grid gallery of completed projects
- Filter by project type (Villa, Apartment, Commercial)
- Filter by style aesthetic
- Each case study: hero image, project stats, before/after (if available), testimonial

### FR-005: About / VN CASA Advantage
- Story of Lecong Furniture City
- Factory network visualization (160+ partners)
- Quality control process timeline
- Trust badges and certifications
- Team/leadership section (optional)

### FR-006: Global Concierge (Contact)
- Lead capture form: Name, Email, Phone, Project Type, Budget Range, Message
- WhatsApp click-to-chat integration
- Email fallback
- Form validation with semantic error states
- Success state with expected response time

### FR-007: AI Concierge Agent
- Floating chat widget (bottom-right)
- Context-aware: understands furniture styles, materials, budgets, shipping
- Pre-qualifies leads through conversational flow
- Routes to human team via WhatsApp/email when appropriate
- Knowledge base: 160+ factory capabilities, material differences, logistics

## Non-Functional Requirements

### NFR-001: Performance
- First Contentful Paint < 1.2s
- Largest Contentful Paint < 2.5s
- Cumulative Layout Shift < 0.1
- Images served via Next.js Image optimization with WebP/AVIF
- Video lazy-loaded with poster frames

### NFR-002: SEO
- Semantic HTML structure
- Meta tags per page
- Structured data (LocalBusiness, Product, Organization)
- Sitemap generation
- robots.txt

### NFR-003: Accessibility
- WCAG 2.1 AA compliance
- Keyboard navigation
- Focus indicators
- Alt text for all images
- Reduced motion support

### NFR-004: Internationalization
- English primary (global audience)
- Chinese (Simplified) secondary for domestic market
- RTL considerations for Middle Eastern markets

### NFR-005: Responsive
- Mobile-first approach
- Breakpoints: 768px (tablet), 1024px (desktop), 1440px (wide)
- Touch-friendly interactions
- Hamburger navigation below 768px

## Design Requirements

### DR-001: Visual Identity
- Follow DESIGN.md specification exactly
- No deviation from color palette, typography, or spacing system
- Photography must be high-resolution, professionally lit, lifestyle context
- No stock-photo aesthetic

### DR-002: Animation
- Page transitions: 400ms ease-out
- Scroll reveals: elements fade-up 24px with 300ms delay stagger
- Hover states: 200ms transitions
- Hero parallax: subtle 10% depth on scroll
- Loading skeletons for dynamic content

### DR-003: Content
- All copy must reflect luxury positioning
- No price-focused language in primary messaging
- Emphasize craftsmanship, curation, and lifestyle
- Factory pricing mentioned as "fair direct pricing" not "cheap"
