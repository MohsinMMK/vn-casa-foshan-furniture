## Mission
Build the About page (The VN CASA Advantage) and the Global Concierge (Contact) page. The About page tells the story of Lecong Furniture City and the factory network. The Contact page is the primary lead capture surface with a form integrated to WhatsApp.

## Dependencies
- **Task:** VN-002 (Layout shell must exist)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/app/about/page.tsx`
- `web/src/app/contact/page.tsx`
- `web/src/components/about/StorySection.tsx`
- `web/src/components/about/FactoryMap.tsx`
- `web/src/components/about/ProcessSection.tsx`
- `web/src/components/contact/ContactForm.tsx`
- `web/src/components/contact/WhatsAppCTA.tsx`

## Step 1: About — Hero & Story
- [ ] Hero with image of Lecong Furniture City or factory interior
- [ ] Headline: "The VN CASA Advantage" in display-lg
- [ ] Origin story: founding in Foshan, Lecong Furniture City context
- [ ] Editorial long-form text with pull quotes
- [ ] "160+ Factories" visual representation (grid of factory cards or animated counter)

## Step 2: About — Quality Control Process
- [ ] Visual timeline: Sourcing → Inspection → Production Monitoring → Pre-Shipment QC → Delivery
- [ ] Each step with icon and description
- [ ] Trust badges/certifications section
- [ ] 98.3% satisfaction rate highlighted prominently

## Step 3: About — Global Reach
- [ ] World map visualization (simplified SVG or static image with hotspot markers)
- [ ] "100+ Countries" with key markets highlighted
- [ ] Shipping/logistics expertise section

## Step 4: Contact — Lead Capture Form
- [ ] Form fields: Full Name, Email, Phone, Project Type (Villa/Apartment/Other), Budget Range, Message
- [ ] All inputs styled per DESIGN.md input component
- [ ] Validation with inline error states (semantic colors)
- [ ] Success state with confirmation message and expected response time
- [ ] Form data structured for CRM integration

## Step 5: Contact — WhatsApp Integration
- [ ] Prominent WhatsApp CTA card with phone number (+86 18138525284)
- [ ] Click-to-chat link (wa.me/8618138525284)
- [ ] Contextual message pre-fill: "Hi VN CASA, I'm interested in furnishing my..."
- [ ] Secondary email fallback: vnfurnitureshop@gmail.com
- [ ] Office location card: Lecong Furniture City, Shunde District, Foshan

## Step 6: Contact Page Layout
- [ ] Split layout: form left (55%), contact info + WhatsApp right (45%)
- [ ] Stacked on mobile
- [ ] Dark accent section at bottom with urgent CTA

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Test form validation for all fields
- [ ] Test WhatsApp link opens correctly
- [ ] Verify responsive layout

## Do NOT
- Do not use generic contact form styling — follow DESIGN.md exactly
- Do not expose sensitive factory partner information

## Must Update
- Create about and contact component directories

## Check If Affected
- `web/src/components/ui/Input.tsx`
- `web/src/components/ui/Button.tsx`

## Git Commit Convention
- Prefix: `[VN-007]`

## Amendments
---
