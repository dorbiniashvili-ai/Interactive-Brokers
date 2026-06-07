---
version: alpha
name: Ferrari-design-analysis
description: A luxury-automotive brand whose marketing surfaces read as cinematic editorial. The base canvas is **near-black** (`#181818`) holding pure white display type; white-canvas bands appear only inside specific editorial contexts (preowned listings, pricing tables). The single brand voltage is **Rosso Corsa** (`#da291c`) — the iconic Ferrari racing red — used scarcely on primary CTAs, the Cavallino mark, and Formula 1 race-position highlights. Type runs **FerrariSans** at modest weights (display 500, body 400) — never bombastic. Spacing follows an explicit 8px token ladder (`xxxs` 4px through `super` 128px); generous editorial pacing throughout. The brand's strongest visual signature is the **full-bleed cinematic hero photograph** that fills the viewport top with car photography, model details, or trackside livery — followed by a tighter editorial body layout below.

colors:
  primary: "#da291c"
  primary-active: "#b01e0a"
  primary-hover: "#9d2211"
  ink: "#ffffff"
  body: "#969696"
  body-strong: "#ffffff"
  body-on-light: "#181818"
  muted: "#666666"
  muted-soft: "#8f8f8f"
  hairline: "#303030"
  hairline-on-light: "#d2d2d2"
  hairline-soft: "#ebebeb"
  canvas: "#181818"
  canvas-elevated: "#303030"
  canvas-light: "#ffffff"
  surface-card: "#303030"
  surface-soft-light: "#f7f7f7"
  surface-strong-light: "#ebebeb"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-light: "#181818"
  accent-yellow-hypersail: "#fff200"
  accent-yellow: "#f6e500"
  semantic-info: "#4c98b9"
  semantic-success: "#03904a"
  semantic-warning: "#f13a2c"

typography:
  display-mega:
    fontFamily: "'FerrariSans', -apple-system, system-ui, sans-serif"
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -1.6px
  display-xl:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1.12px
  display-lg:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.36px
  display-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.195px
  title-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  title-sm:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.08px
  body-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 1.1px
    textTransform: uppercase
  button:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 1.4px
    textTransform: uppercase
  nav-link:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.65px
    textTransform: uppercase
  number-display:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.6px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px

spacing:
  xxxs: 4px
  xxs: 8px
  xs: 16px
  sm: 24px
  md: 32px
  lg: 48px
  xl: 64px
  xxl: 96px
  super: 128px

components:
  top-nav-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  top-nav-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 14px 32px
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
  button-outline-on-dark:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-outline-on-light:
    backgroundColor: transparent
    textColor: "{colors.body-on-light}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  hero-band-cinema:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 0
  hero-band-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.display-xl}"
    padding: 96px
  feature-card-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 0
  feature-card-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 32px
  livery-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  preowned-listing-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  spec-cell:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.number-display}"
    padding: 24px 0
  race-position-cell:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.number-display}"
  race-calendar-row:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 16px 0
  driver-card:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  text-input-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
    height: 48px
  text-input-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
    height: 48px
  badge-pill:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.full}"
    padding: 4px 12px
  cta-band-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  newsletter-input-band:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 32px
  footer-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

# Ferrari Design System

Ferrari's marketing site reads as cinematic editorial — closer to a luxury-magazine spread than a typical car-OEM site. The foundational palette emphasizes near-black (`#181818`) with sparingly applied Rosso Corsa (`#da291c`) reserved for primary interactions, iconography, and race-position indicators.

Typographic choices center on FerrariSans at measured weights—display 500, body 400—with uppercase labels rendered at precise letter-spacing. Display copy never employs bold weight; photography provides the visual narrative weight instead.

Spacing adheres to a 4-pixel base unit scaled across nine named tokens (`xxxs` through `super`), enabling editorial breathing room while maintaining visual precision. The brand's defining characteristic remains the full-bleed cinematic hero photograph, serving as primary depth treatment.

## Key Characteristics

- Rosso Corsa accent restricted to primary CTAs, Cavallino mark, F1 race-position callouts
- Near-black canvas (`#181818`) with light-canvas bands deployed only in editorial-specific contexts
- FerrariSans single-family typographic system
- Display sizing at 500-weight, never bold
- Uppercase CTA labels with 1.4-pixel tracking
- Sharp `0px` corner radius as signature button geometry
- Full-bleed cinematic hero imagery as primary chrome
- Eight-step spacing token system with named scale
- Elevation achieved through brightness-step and photographic depth rather than drop shadows

## Colors

### Brand & Accent

**Rosso Corsa** (`#da291c`) functions as the solitary accent—deployed on primary CTA fills, the Cavallino trademark, and F1 driver-position highlights. Active state darkens to `#b01e0a`; a documented hover-darker variant (`#9d2211`) exists for reference but remains unused per brand no-hover policy.

**Hypersail Yellow** (`#fff200`) and a secondary **Yellow** (`#f6e500`) serve as sub-brand accents scoped exclusively to the Hypersail sailing program and global focus-ring treatment.

### Surface

Canvas surfaces employ near-black (`#181818`) as baseline with an elevated step (`#303030`) for card and panel containers. Light editorial bands introduce pure white (`#ffffff`) for preowned listings and pricing contexts. Soft-light variants (`#f7f7f7` and `#ebebeb`) enable alternating surface rhythm within light-canvas zones.

### Hairlines & Dividers

Divider lines use `#303030` on dark surfaces (equivalent to canvas-elevated) at 1-pixel weight. Light-canvas dividers step to `#d2d2d2`, with a softer alternative at `#ebebeb`.

### Text Palette

**Ink** (`#ffffff`) carries display and emphasized body on dark canvas. Default body text steps to `#969696` (muted), with sub-titles and captions at `#666666`. On light-canvas bands, body text inverts to `#181818`, maintaining readable contrast hierarchy.

### Semantic

Info badges employ `#4c98b9`, success confirmations render as `#03904a`, and validation warnings surface as `#f13a2c`.

## Typography

### Font Family & Fallback

FerrariSans is the licensed single sans family across every text role. Fallback sequence: `-apple-system, system-ui, sans-serif`. No display/body family differentiation. Open-source substitutes: **Inter** at weight 500 (with -1% letter-spacing) or **Söhne** for humanist proportions.

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Primary Use |
|---|---|---|---|---|---|
| display-mega | 80px | 500 | 1.05 | -1.6px | Homepage primary headline |
| display-xl | 56px | 500 | 1.1 | -1.12px | Subsidiary hero sections |
| display-lg | 36px | 500 | 1.2 | -0.36px | Section headings, livery callouts |
| display-md | 26px | 500 | 1.5 | 0.195px | Sub-section heads |
| title-md | 18px | 700 | 1.2 | 0 | Component titles |
| title-sm | 16px | 500 | 1.4 | 0.08px | List item labels |
| body-md | 14px | 400 | 1.5 | 0 | Default running text |
| body-sm | 13px | 400 | 1.5 | 0 | Footer body text |
| caption | 12px | 400 | 1.4 | 0 | Photo captions |
| caption-uppercase | 11px | 600 | 1.4 | 1.1px | Section labels, badges |
| button | 14px | 700 | 1.0 | 1.4px | CTA pill labels (uppercase) |
| nav-link | 13px | 600 | 1.4 | 0.65px | Top-nav menu items (uppercase) |
| number-display | 80px | 700 | 1.0 | -1.6px | Race position, spec values |

### Typographic Principles

Display weight stays at 500. Editorial confidence, not bombastic. Cinematic photography carries the visual load; type operates as refined supporting hierarchy rather than competing visual element.

CTA labels are uppercase with 1.4px tracking. This voice extends to navigation items at 0.65-pixel tracking, maintaining consistent luxury-precision tonality.

Negative letter-spacing applies exclusively to display sizing (−0.36px through −1.6px); body composition remains at neutral (0px) spacing.

## Layout

### Spacing Token Ladder

Base unit: 4 pixels. Named tokens: `xxxs` (4) / `xxs` (8) / `xs` (16) / `sm` (24) / `md` (32) / `lg` (48) / `xl` (64) / `xxl` (96) / `super` (128).

Major bands employ `xxl` padding (96px); hero band depth reserves `super` (128px).

### Grid & Container Bounds

Max content width: ~1280px on editorial bands. Hero photography goes full-bleed. Layout grids follow 12-column editorial structure with feature-card layouts shifting between 2-up (desktop hero splits), 3-up (benefit grids), and 4-up (preowned listing tiles). Footer deploys 5-column at desktop.

### Whitespace Philosophy

Generous editorial pacing throughout. Cinematic hero imagery occupies substantial viewport real-estate with body sections sitting in tighter editorial rhythm beneath.

## Elevation & Depth

The system employs "photographic depth + brightness-step" elevation rather than shadow-based layers. Single soft-small shadow tier (`0 4px 8px rgba(0,0,0,0.1)`) applies to hovered cards.

| Level | Treatment | Context |
|---|---|---|
| Flat | `#181818` canvas | Body bands, footers |
| Elevated card | `#303030` | Driver cards, livery plates |
| Light-canvas | `#ffffff` | Preowned listings, pricing |
| Divider | 1px `#303030` / `#d2d2d2` | Card outlines, section breaks |
| Soft shadow | `0 4px 8px rgba(0,0,0,0.1)` | Hovered state (singular tier) |
| Photographic | Full-bleed imagery | Hero, livery sections |

Decorative gradient treatments include a Rosso Corsa progression (`linear-gradient(180deg, #a00c01, #da291c 64%)`) for accent band emphasis and a dark atmospheric gradient (`linear-gradient(180deg, #3c3c3c, #030303 64%)`) at section transitions.

## Shapes

### Border Radius Vocabulary

| Token | Value | Application |
|---|---|---|
| none | 0px | CTAs, cards, bands (dominant) |
| xs | 2px | Compact badges (exceptional) |
| sm | 4px | Form input fields |
| md | 6px | Compact cards (rare) |
| lg | 8px | Mobile collapse cards |
| xl | 12px | Modal/dialog corners |
| full | 9999px | Avatar plates, badge pills |

The radius vocabulary is sharp by default. Sharp corners (`0px`) define signature button geometry; pill geometry (`9999px`) reserves exclusively for badge labels.

## Components

### Navigation

**`top-nav-on-dark`** — Default dark-canvas navigation at 64px height. Layout: Cavallino mark left, primary menu horizontal (Models / F1 / Lifestyle / Owners / Preowned), language picker plus utilities right. Menu items render uppercase with 0.65-pixel tracking.

**`top-nav-on-light`** — White-canvas variant for light editorial bands.

### Button Family

**`button-primary`** — Rosso Corsa CTA with `#da291c` fill, white text, 14px / 700 / uppercase / 1.4px tracking, 14×32px padding, 48px height, **0px sharp corners**.

**`button-primary-active`** — Press state, darkened to `#b01e0a`.

**`button-outline-on-dark`** — Transparent with 1px white border, sharp corners, inverse on dark canvas.

**`button-outline-on-light`** — Light-canvas variant with dark-ink 1px border.

**`button-tertiary-text`** — Inline text link maintaining uppercase, tracked voice.

### Hero Bands

**`hero-band-cinema`** — Full-bleed cinematic photograph as viewport floor. Dark canvas underlay, headline in `display-mega` (80px / 500 / −1.6px) floats over photo bottom or sits in tight band beneath. Single primary CTA plus outline variant. Zero padding—image fills edge-to-edge.

**`hero-band-light`** — White-canvas hero variant, 96px padding, `display-xl` sizing.

### Card Components

**`feature-card-photo`** — Image-first card on dark canvas. Photo fills top edge-to-edge; title plus body sit beneath in tight typography, 0px corners.

**`feature-card-light`** — Light-canvas variant, 32px padding, white background.

**`driver-card`** — F1 driver portrait card, elevated canvas background (`#303030`), 24px padding, layout: portrait plus name plus race number plus team badge.

### Editorial Surfaces

**`livery-band`** — Rosso Corsa accent band spanning full width, `display-lg` sizing, 96px padding. Standout livery callout between dark editorial sections.

**`preowned-listing-card`** — Preowned Ferrari grid tile, light-canvas background, 24px padding. Layout: car photo top, model name, year/mileage, price.

### Spec & Race Data

**`spec-cell`** — Technical specification callout, `number-display` sizing (80px / 700 / −1.6px white), label below in `caption-uppercase`.

**`race-position-cell`** — F1 finishing position, identical geometry but Rosso Corsa text color reinforcing racing identity.

**`race-calendar-row`** — Hairline-divided calendar row, date column left, race name plus circuit middle, results column right.

### Forms & Micro-UI

**`text-input-on-dark`** — Dark-canvas input, `#181818` background, 1px `#303030` border, 4px corner radius, 14×16px padding, 48px height.

**`text-input-on-light`** — Light-canvas variant.

**`badge-pill`** — Uppercase pill label, elevated canvas fill (`#303030`), `caption-uppercase` sizing, 9999px radius, 4×12px padding. Only UI context for pill geometry.

### CTA & Footer Zones

**`newsletter-input-band`** — Newsletter signup container, elevated canvas background, 32px padding, 4px radius. Inline email input plus primary CTA.

**`cta-band-dark`** — Pre-footer accent band, dark canvas, centered `display-lg` headline, single Rosso Corsa CTA, 96px padding.

**`footer-dark`** — Closing footer, dark canvas, `body` (70% opacity gray) text color, 5-column link structure, 64×48px padding.

**`footer-link`** — Transparent footer link, `body` color, `body-sm` sizing.

## Do's and Don'ts

### Do
- Reserve Rosso Corsa for primary CTAs, the Cavallino mark, and F1 race-position highlights.
- Set every CTA at 0px sharp corners — the brand's signature precision.
- Render CTA labels in uppercase with 1.4px tracking.
- Pair every hero with a full-bleed cinematic photograph.
- Use the explicit 8px spacing ladder rather than ad-hoc px values.
- Keep display weight at 500 — never bold.

### Don't
- Don't introduce saturated brand colors beyond Rosso Corsa.
- Don't employ rounded or pill CTAs; 0px sharp corners define signature button expression.
- Don't bold display copy; cinematic imagery carries visual weight.
- Don't apply Hypersail yellow outside sailing-program contexts.
- Don't use pure black canvas; brand canvas maintains warmth at `#181818`.
- Don't deploy drop-shadow elevation tiers; photography plus brightness-step conveys depth.
- Don't extract CTA color from third-party widget injections (cookie consent, analytics).

## Responsive Behavior

### Breakpoints

| Viewport | Width | Key Adjustments |
|---|---|---|
| Mobile | < 640px | Hero image crops vertically; h1 80→32px; feature grid 1-up; nav hamburger; preowned 1-up |
| Tablet | 640–1024px | Hero h1 56px; feature grid 2-up; preowned 2-up |
| Desktop | 1024–1280px | Full h1 80px; feature grid 3-up; preowned 4-up |
| Wide | > 1280px | Editorial body caps 1280px; hero continues full-bleed |

### Touch & Interaction Targets

Primary CTA at 48px height — at WCAG AAA (44 × 44). Navigation items render uppercase with 0.65px tracking, padded for an effective 48px tap area.

### Collapse Strategy

Top nav transitions to hamburger below 768px. Hero photography reframes per viewport via art direction—desktop delivers wide cinematic breadth; mobile crops tighter or shifts to vertical framing. Feature card grids cascade: 4-up → 3-up → 2-up → 1-up. F1 driver cards: 2-up desktop, 1-up mobile.

## Iteration Guide

1. Focus single component refinement per cycle.
2. CTAs and cards default to `rounded.none` (0px sharp). Pill geometry exclusively for badges.
3. Variants live as separate `components:` entries.
4. Deploy `{token.refs}` everywhere—never inline hex values.
5. Hover state behavior remains undocumented.
6. FerrariSans 500 for display, 400/700 for body. Uppercase plus tracking on CTAs and nav.
7. Rosso Corsa remains scarce—primary CTAs, Cavallino, race-position highlights only.
8. Leverage explicit 8px named spacing ladder.

## Known Gaps

- FerrariSans remains licensed; Inter at weight 500 or Söhne serve as documented substitutes.
- Animation timings (hero parallax, livery band entrance, race counter) fall outside scope.
- In-product surfaces (preowned configurator, F1 telemetry overlays) only partially visible via marketing-surface captures.
- Form validation states beyond focus remain invisible on captured surfaces.
- Hypersail yellow tokens extracted but scoped exclusively to Hypersail sailing program context.
