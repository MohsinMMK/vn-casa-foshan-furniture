## Mission
Build the AI Concierge chat widget — a floating conversational agent that pre-qualifies leads, answers furniture questions, and routes inquiries to the human team via WhatsApp or email. The widget must feel like a luxury concierge, not a generic chatbot.

## Dependencies
- **Task:** VN-002 (Layout shell must exist)

## Context to Read First
- `DESIGN.md`
- `.planning/REQUIREMENTS.md`

## File Scope
- `web/src/components/concierge/ChatWidget.tsx`
- `web/src/components/concierge/ChatWindow.tsx`
- `web/src/components/concierge/MessageBubble.tsx`
- `web/src/components/concierge/QuickReplies.tsx`
- `web/src/lib/concierge/knowledge-base.ts`
- `web/src/lib/concierge/flows.ts`
- `web/src/app/api/concierge/route.ts`

## Step 1: Chat Widget UI
- [ ] Floating action button bottom-right, bronze primary color
- [ ] Open/close animation with Framer Motion (scale + fade)
- [ ] Chat window: 380px wide, 560px tall, rounded-lg, surface-card background
- [ ] Header: "VN CASA Concierge" with avatar, status indicator, close button
- [ ] Messages area with scroll
- [ ] Input field with send button at bottom
- [ ] Mobile: full-screen overlay when open

## Step 2: Message Components
- [ ] User message bubble: right-aligned, canvas-warm background
- [ ] Bot message bubble: left-aligned, surface-elevated background
- [ ] Typing indicator with animated dots
- [ ] Quick reply chips (pill buttons) for common options
- [ ] Timestamp on messages
- [ ] Smooth scroll to latest message

## Step 3: Knowledge Base
- [ ] Create `knowledge-base.ts` with structured furniture expertise:
  - Foshan/Lecong Furniture City context
  - Material differences: solid wood, marble, engineered wood, upholstery
  - Style definitions: Minimalism, Eclectic, Light Luxury
  - Budget ranges: Compact ($15K–$35K), Villa ($150K+)
  - Shipping/logistics basics
  - Process: consultation → curation → production → delivery
- [ ] FAQ responses for 10+ common questions
- [ ] All responses written in luxury brand voice per DESIGN.md philosophy

## Step 4: Conversation Flows
- [ ] Greeting flow: welcome + ask project type
- [ ] Qualification flow: budget, timeline, style preference, room count
- [ ] Product inquiry flow: style/room filter guidance
- [ ] Handoff flow: when to route to human (complex custom requests, ready to purchase)
- [ ] Human routing: generate WhatsApp link with pre-filled context or email draft
- [ ] Context accumulation: pass collected data to handoff

## Step 5: API Route
- [ ] Create `/api/concierge` route handler
- [ ] Simple rule-based response engine (no external AI dependency for v1)
- [ ] Intent matching based on keywords and flow state
- [ ] Session persistence via cookie/localStorage
- [ ] Rate limiting basic protection

## Step 6: Integration
- [ ] Mount ChatWidget in root layout (appears on all pages)
- [ ] Context-aware: detect current page and offer relevant help
- [ ] Minimize on route change, restore on user action
- [ ] Unread message indicator on FAB when closed

## Testing & Verification
- [ ] Run `npm run build` successfully
- [ ] Test all conversation flows manually
- [ ] Test WhatsApp handoff with generated link
- [ ] Verify widget responsive behavior

## Do NOT
- Do not use generic chatbot UI — must feel like luxury concierge
- Do not make responses too long — keep them conversational and brief
- Do not claim AI is human — be transparent it's a digital concierge

## Must Update
- `web/src/app/layout.tsx` (add ChatWidget)
- Create concierge components and lib directories

## Check If Affected
- `web/src/components/ui/Button.tsx`
- `web/src/components/ui/Input.tsx`

## Git Commit Convention
- Prefix: `[VN-008]`

## Amendments
---
