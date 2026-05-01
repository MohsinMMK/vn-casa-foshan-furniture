---
version: alpha
name: VN CASA
brand: VN CASA Foshan Furniture
description: >
  A luxury furniture buying agency design system rooted in " curated beautiful living."
  Warm editorial minimalism meets architectural precision — think Kinfolk meets
  Molteni&C showroom. A soft ivory canvas carries deep espresso typography,
  brushed bronze accents, and breathing room that lets furniture photography dominate.
  Every surface whispers craftsmanship rather than shouting price.

colors:
  # Brand & Accent
  primary: "#B87333"
  primary-hover: "#9A5E29"
  primary-muted: "#D4A574"
  on-primary: "#FFFFFF"

  # Surface
  canvas: "#FAF8F5"
  canvas-warm: "#F5F0EA"
  surface-card: "#FFFFFF"
  surface-elevated: "#F0EBE3"
  surface-dark: "#1A1714"

  # Hairlines & Borders
  hairline: "#E8E2DA"
  hairline-strong: "#D5CFC6"
  border-dark: "#3A3530"

  # Text
  ink: "#1A1714"
  body: "#3D3833"
  muted: "#8A847A"
  caption: "#A8A198"
  on-dark: "#F5F0EA"
  on-dark-muted: "#A8A198"

  # Semantic
  success: "#4A7C59"
  warning: "#C9A227"
  error: "#B54242"

  # Depth overlays
  overlay-light: "rgba(250, 248, 245, 0.85)"
  overlay-dark: "rgba(26, 23, 20, 0.60)"

typography:
  # Display — Cormorant Garamond for editorial luxury
  display-xl:
    fontFamily: "'Cormorant Garamond', 'Playfair Display', Georgia, serif"
    fontSize: 88px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -2px
  display-lg:
    fontFamily: "'Cormorant Garamond', 'Playfair Display', Georgia, serif"
    fontSize: 64px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -1.5px
  display-md:
    fontFamily: "'Cormorant Garamond', 'Playfair Display', Georgia, serif"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -1px
  display-sm:
    fontFamily: "'Cormorant Garamond', 'Playfair Display', Georgia, serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.5px

  # Body — Inter for clean readability
  body-lg:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0
  body-md:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0
  body-sm:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0

  # UI Labels — tight, architectural
  label:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.08em
    textTransform: uppercase
  button:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.04em

  # Accent — for prices, metadata
  accent:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em

rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  pill: 9999px

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  4xl: 96px
  5xl: 128px
  section: 160px
  section-sm: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 14px 32px
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 14px 32px
    border: "1px solid {colors.hairline-strong}"
    height: 48px
  button-secondary-hover:
    backgroundColor: "{colors.canvas-warm}"
    border: "1px solid {colors.hairline-strong}"
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  button-ghost-hover:
    backgroundColor: "{colors.canvas-warm}"

  card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 0
    border: "1px solid {colors.hairline}"
  card-hover:
    border: "1px solid {colors.hairline-strong}"
    shadow: "0 8px 32px rgba(26, 23, 20, 0.08)"

  input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 14px 18px
    height: 52px
    border: "1px solid {colors.hairline}"
  input-focus:
    border: "1px solid {colors.primary-muted}"
    ring: "2px solid {colors.primary-muted}"

  nav-link:
    typography: "{typography.label}"
    textColor: "{colors.body}"
    padding: 8px 0
  nav-link-hover:
    textColor: "{colors.ink}"
  nav-link-active:
    textColor: "{colors.primary}"

  badge:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: 6px 14px

  tag-style:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: 8px 16px

  divider:
    color: "{colors.hairline}"
    height: 1px
  divider-vertical:
    color: "{colors.hairline}"
    width: 1px

---

## Overview

VN CASA's visual identity translates the tactile warmth of a Foshan furniture showroom into digital space. The design language is **"quiet luxury"** — every pixel exists in service of the furniture, never competing with it.

The aesthetic borrows from three worlds: the editorial restraint of *Kinfolk* magazine, the architectural confidence of a *Molteni&C* catalog, and the spatial generosity of a *Tadao Ando* gallery. The result is a canvas that feels expensive without being ostentatious, warm without being rustic, modern without being cold.

**Key Characteristics:**
- **Photography-first hierarchy**: 70%+ of viewport real estate goes to imagery. Text is a caption to the visual story.
- **Single warm accent**: Brushed bronze `{colors.primary}` (#B87333) carries every CTA, active state, and brand punctuation. Used sparingly — never more than one bronze moment per screen fold.
- **Serif display, sans-serif body**: Cormorant Garamond headlines provide editorial gravitas; Inter body text ensures functional clarity.
- **Hairline borders, zero heavy shadows**: Surfaces separate via 1px `{colors.hairline}` lines, never drop shadows. Depth comes from whitespace, not elevation.
- **Generous section spacing**: 160px between major sections. The page breathes like a gallery walk.
- **Asymmetric editorial grids**: Product cards and case studies use intentional imbalance — large hero image left, small detail right — mimicking magazine spreads.

## Colors

### Brand & Accent
- **Brushed Bronze** (`{colors.primary}` — #B87333): The soul of the brand. Used on primary CTAs, active navigation indicators, price highlights, and contact touchpoints. Inspired by aged brass hardware on solid walnut furniture.
- **Deep Bronze** (`{colors.primary-hover}` — #9A5E29): Hover and pressed state. Darker, richer.
- **Muted Bronze** (`{colors.primary-muted}` — #D4A574): Decorative accents, focus rings, divider details. Never used for text.
- **On-Primary** (`{colors.on-primary}` — #FFFFFF): Text sitting on bronze backgrounds.

### Surface
- **Canvas** (`{colors.canvas}` — #FAF8F5): The default page floor. A warm ivory — softer than pure white, calmer than cream. Evokes linen upholstery and gallery walls.
- **Canvas Warm** (`{colors.canvas-warm}` — #F5F0EA): Alternate section background. Slightly deeper warmth for section alternation and card hover states.
- **Surface Card** (`{colors.surface-card}` — #FFFFFF): Pure white for product cards, modals, and elevated content plates. Floats a half-step above the canvas.
- **Surface Elevated** (`{colors.surface-elevated}` — #F0EBE3): Subtle warmth for secondary cards, dropdown menus, and tooltip backgrounds.
- **Surface Dark** (`{colors.surface-dark}` — #1A1714): Footer, dark sections, and cinematic hero overlays. Deep espresso brown, not pure black.

### Hairlines & Borders
- **Hairline** (`{colors.hairline}` — #E8E2DA): Default divider and card border. Nearly invisible but structurally essential.
- **Hairline Strong** (`{colors.hairline-strong}` — #D5CFC6): Active borders, secondary button outlines, form input resting state.
- **Border Dark** (`{colors.border-dark}` — #3A3530): Dividers on dark surfaces.

### Text
- **Ink** (`{colors.ink}` — #1A1714): Headlines and primary text. Deep espresso, softer than pure black.
- **Body** (`{colors.body}` — #3D3833): Paragraph text and secondary content.
- **Muted** (`{colors.muted}` — #8A847A): Captions, metadata, timestamps, disabled states.
- **Caption** (`{colors.caption}` — #A8A198): The faintest readable text — image credits, legal footnotes.
- **On-Dark** (`{colors.on-dark}` — #F5F0EA): Primary text on dark backgrounds.
- **On-Dark Muted** (`{colors.on-dark-muted}` — #A8A198): Secondary text on dark backgrounds.

### Semantic
- **Success** (`{colors.success}` — #4A7C59): Form validation, confirmation states. Muted forest green.
- **Warning** (`{colors.warning}` — #C9A227): Caution states. Muted gold.
- **Error** (`{colors.error}` — #B54242): Form errors, destructive actions. Brick red, not bright red.

## Typography

### Font Families
- **Display / Headlines**: `Cormorant Garamond`, with `Playfair Display` and Georgia as fallbacks. A high-contrast serif with elegant thin strokes. Weight 300 for display sizes provides airy sophistication; weight 400 for smaller display sizes maintains readability.
- **Body / UI**: `Inter`, with system sans-serif fallbacks. Clean, neutral, excellent international character support for global clientele.

### Scale

| Token | Size | Weight | Line Height | Letter Spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| `display-xl` | 88px | 300 | 1.05 | -2px | Hero headlines on desktop |
| `display-lg` | 64px | 300 | 1.10 | -1.5px | Section headlines |
| `display-md` | 48px | 400 | 1.15 | -1px | Subsection headlines |
| `display-sm` | 32px | 400 | 1.20 | -0.5px | Card titles, small sections |
| `body-lg` | 18px | 400 | 1.70 | 0 | Lead paragraphs, descriptions |
| `body-md` | 16px | 400 | 1.65 | 0 | Standard paragraphs, form text |
| `body-sm` | 14px | 400 | 1.55 | 0 | Captions, metadata, card descriptions |
| `label` | 12px | 500 | 1.00 | 0.08em | Navigation, categories, tags |
| `button` | 13px | 500 | 1.00 | 0.04em | Button text, CTAs |
| `accent` | 14px | 400 | 1.40 | 0.02em | Prices, measurements, specs |

### Principles
- Display sizes use **negative letter-spacing** to create tight, magazine-like headlines. The large sizes (88px, 64px) use weight 300 for ethereal elegance.
- Body text uses **generous line-height** (1.65–1.70) for comfortable reading of product descriptions and case study narratives.
- Labels are **uppercase with wide tracking** (0.08em) to feel architectural and intentional, like wayfinding in a gallery.
- **No more than two font weights** on any single screen. Hierarchy is achieved through size, spacing, and color — not weight variation.

### Note on Font Substitutes
If Cormorant Garamond cannot be loaded, Playfair Display provides similar editorial character. Both are Google Fonts and load reliably in China. Inter is self-hostable or available via CDN.

## Layout

### Spacing System
Base unit: 4px. All spacing values are multiples of 4, creating a harmonious rhythm.

| Token | Value | Use Case |
|-------|-------|----------|
| `xs` | 4px | Icon gaps, tight inline spacing |
| `sm` | 8px | Small component padding, grid gaps |
| `md` | 16px | Default component padding, card internal spacing |
| `lg` | 24px | Section internal padding, form field gaps |
| `xl` | 32px | Card padding, modal padding |
| `2xl` | 48px | Small section separations |
| `3xl` | 64px | Medium section separations |
| `4xl` | 96px | Large section separations |
| `5xl` | 128px | Extra-large breaks |
| `section` | 160px | Major section vertical padding (desktop) |
| `section-sm` | 96px | Major section vertical padding (mobile) |

### Grid & Container
- **Max content width**: 1440px. Content is centered with auto margins.
- **Grid system**: 12-column with 24px gutters. Asymmetric layouts use 7:5, 5:7, or 8:4 splits for editorial dynamism.
- **Page padding**: 48px on desktop, 24px on tablet, 16px on mobile.
- **Content cap**: Text blocks max-width 640px for optimal reading measure.

### Whitespace Philosophy
Whitespace is not empty space — it is breathing room for craftsmanship. Sections are separated by 160px vertical padding on desktop. Within sections, elements have generous internal padding (32px–48px). The goal is to make each piece of furniture feel like it is displayed on its own pedestal.

## Elevation

VN CASA uses a **flat, shadow-averse elevation system**. Depth is created through:
1. **Layer separation**: `{colors.canvas}` → `{colors.surface-card}` → `{colors.surface-elevated}` provides three physical tiers without shadows.
2. **Hairline borders**: 1px lines in `{colors.hairline}` separate cards and sections.
3. **Subtle ambient shadows** appear only on hover: `0 8px 32px rgba(26, 23, 20, 0.08)` for cards, creating a gentle lift without visual noise.
4. **Dark overlay**: `{colors.overlay-dark}` (60% opacity espresso) sits beneath hero text on full-bleed photography.

No heavy drop shadows. No elevated nav bars. The UI disappears so the furniture speaks.

## Shapes

- **Cards**: `{rounded.lg}` (12px) — soft but not playful.
- **Buttons**: `{rounded.pill}` (9999px) — elegant, continuous, like turned wood.
- **Images**: Mix of `{rounded.lg}` for product cards and `{rounded.none}` (0px) for full-bleed editorial imagery.
- **Inputs**: `{rounded.md}` (8px) — functional, slightly softer than sharp corners.
- **Tags/Badges**: `{rounded.sm}` (4px) for style tags, `{rounded.pill}` for category pills.

## Components

**`button-primary`** — The signature CTA. Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.button}`, padding 14px × 32px, rounded `{rounded.pill}` (full pill), height 48px. Hover shifts to `{colors.primary-hover}`. Used for "Get Quote", "View Collection", "Contact Concierge".

**`button-secondary`** — Outlined alternative. Transparent background, text `{colors.ink}`, 1px `{colors.hairline-strong}` border, same padding and pill shape. Hover fills with `{colors.canvas-warm}`. Used for "Learn More", secondary actions.

**`button-ghost`** — Minimal text button. No border, no background. Text `{colors.ink}` with `{typography.button}`. Hover adds `{colors.canvas-warm}` background. Used for "Read Story", "View Details".

**`card`** — Product and case study cards. Background `{colors.surface-card}`, rounded `{rounded.lg}` (12px), no padding (image bleeds to edge), 1px `{colors.hairline}` border. Text content sits in 24px internal padding below the image. Hover: border shifts to `{colors.hairline-strong}`, subtle shadow `0 8px 32px rgba(26, 23, 20, 0.08)`.

**`card-dark`** — Used for style category cards (Minimalism, Eclectic, Light Luxury). Background `{colors.surface-dark}`, text `{colors.on-dark}`, rounded `{rounded.lg}`. Image overlay with gradient from transparent to `{colors.surface-dark}` at bottom. Text sits on dark gradient.

**`input`** — Lead capture form fields. Background `{colors.surface-card}`, text `{colors.ink}`, rounded `{rounded.md}`, height 52px, padding 14px × 18px, 1px `{colors.hairline}` border. Focus: border `{colors.primary-muted}` with 2px ring. Placeholder text uses `{colors.caption}`.

**`nav-link`** — Top navigation and footer links. `{typography.label}` style, text `{colors.body}`. Hover: `{colors.ink}`. Active/Current: `{colors.primary}`. No underline — a small bronze dot (4px) appears below active items.

**`badge`** — Style and room tags. Background `{colors.canvas-warm}`, text `{colors.muted}`, `{typography.label}`, pill shape, padding 6px × 14px.

**`tag-style`** — Dark category tags overlaid on imagery. Background `{colors.surface-dark}`, text `{colors.on-dark}`, `{typography.label}`, rounded `{rounded.sm}`, padding 8px × 16px.

**`divider`** — Section separators. 1px height, `{colors.hairline}`. Often paired with a small bronze diamond (4px rotated square) centered on the line as a decorative pause.

## Responsive Behavior

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | < 768px | Hamburger nav; hero display-xl 88px→42px; cards stack 1-up; section padding 160px→96px |
| Tablet | 768–1024px | Top nav collapses to condensed; cards 2-up; asymmetric grids become stacked |
| Desktop | 1024–1440px | Full top nav; 3-up product grid; asymmetric editorial layouts active |
| Wide | > 1440px | Content caps at 1440px; outer margins absorb remaining space; hero images expand |

### Touch Targets
- Primary CTAs ≥ 48 × 48px (WCAG AAA).
- Form inputs at 52px height for comfortable thumb interaction.
- Card tap targets span full card area.

### Collapsing Strategy
- Top nav switches to hamburger below 768px with full-screen overlay menu in `{colors.surface-dark}`.
- Card grids drop column count cleanly: 3→2→1.
- Asymmetric editorial layouts (7:5 splits) stack vertically below 1024px.
- Hero text moves from overlay-on-image to below-image on mobile to preserve readability.

## Known Gaps

- Animation and transition timings are intentionally left to implementation discretion. The brand favors slow, deliberate motion (300–500ms) with easing curves that feel like physical objects settling into place.
- Dark mode is not a documented variant. The brand renders one canvas mode with dark sections used intentionally for contrast.
- 3D product configurators and AR view states are not covered — these would require separate interaction design.
- Multi-language typography (Chinese characters for domestic market) may require adjusting display sizes down by 10–15% for equivalent visual weight.
- E-commerce checkout flow UI is out of scope. This system covers discovery, curation, and lead generation only.
