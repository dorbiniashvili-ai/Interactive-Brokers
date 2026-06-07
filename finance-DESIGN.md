---
version: alpha
name: interactive-brokers-finance
description: A professional finance / trading brand. Deep navy canvas (#0B1D3A) with gold (#C9A84C) as the single premium accent. White used for display type and clean editorial bands. Inspired by institutional finance aesthetics — authoritative, precise, trustworthy. Typography runs system sans at measured weights. Sharp 0px corners on CTAs mirror the precision of financial instruments. Spacing follows an 8px token ladder.

colors:
  primary: "#1B3A6B"
  primary-dark: "#0D2040"
  primary-light: "#2B5BA8"
  gold: "#C9A84C"
  gold-light: "#E8C96A"
  gold-dark: "#A07830"
  ink: "#ffffff"
  body: "#94A3B8"
  body-strong: "#ffffff"
  body-on-light: "#1B3A6B"
  muted: "#475569"
  hairline: "#1E3557"
  hairline-on-light: "#E2E8F0"
  canvas: "#0B1D3A"
  canvas-elevated: "#162B50"
  canvas-light: "#ffffff"
  canvas-off-white: "#F5F7FA"
  on-gold: "#0B1D3A"
  on-dark: "#ffffff"
  on-light: "#1B3A6B"
  semantic-success: "#10B981"
  semantic-warning: "#F59E0B"
  semantic-error: "#EF4444"
  semantic-info: "#3B82F6"

typography:
  display-mega:
    fontFamily: "'Segoe UI', 'Arial', system-ui, sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -1.5px
  display-xl:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -1px
  display-lg:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.5px
  display-md:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  title-md:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  body-lg:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
  body-md:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
  body-sm:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label-uppercase:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 2px
    textTransform: uppercase
  button:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 1.4px
    textTransform: uppercase
  nav-link:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.65px
    textTransform: uppercase
  number-display:
    fontFamily: "'Segoe UI', sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.5px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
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
  top-nav:
    backgroundColor: "rgba(11,29,58,0.95)"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
    backdropFilter: blur(12px)
    borderBottom: "1px solid {colors.hairline}"
  button-primary:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.on-gold}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "16px 40px"
    height: 52px
  button-primary-hover:
    backgroundColor: "{colors.gold-light}"
  button-outline-on-dark:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "15px 39px"
    border: "1px solid {colors.ink}"
  button-ghost-gold:
    backgroundColor: transparent
    textColor: "{colors.gold}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "15px 39px"
    border: "1px solid {colors.gold}"
  hero-dark:
    backgroundColor: "linear-gradient(170deg, {colors.canvas}, {colors.primary-dark})"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: "128px 64px"
  stat-cell:
    textColor: "{colors.gold}"
    typography: "{typography.number-display}"
    label: "{typography.label-uppercase}"
  platform-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl}"
    accentBorder: "3px right {colors.gold}"
  module-card:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl}"
  testimonial-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    border: "1px solid {colors.hairline}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  value-table:
    backgroundColor: "{colors.canvas-elevated}"
    border: "1px solid {colors.hairline}"
    rowDivider: "1px solid {colors.hairline}"
  gold-band:
    backgroundColor: "linear-gradient(90deg, {colors.gold-dark}, {colors.gold}, {colors.gold-dark})"
    textColor: "{colors.on-gold}"
    typography: "{typography.display-md}"
    padding: "48px 64px"
  pricing-box:
    backgroundColor: "linear-gradient(135deg, {colors.primary}, {colors.canvas})"
    border: "1px solid rgba(201,168,76,0.3)"
    textColor: "{colors.gold}"
    typography: "{typography.number-display}"
  footer-dark:
    backgroundColor: "#060f1e"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    border: "1px top {colors.hairline}"
    padding: "64px 48px"

# Do's
# - Use gold exclusively for primary CTAs, accent borders, stat numbers, and price callouts
# - Sharp 0px corners on all buttons and cards
# - Dark navy (#0B1D3A) as default canvas; white bands only for trust/editorial contrast
# - Uppercase + 1.4px tracking on all CTA labels
# - Grid background (subtle gold lines) on hero for financial data aesthetic
# - Number display (64-80px bold) for stats, prices, and KPIs

# Don'ts
# - Don't use gold as a background color at scale — it's an accent only
# - Don't round buttons; sharp corners signal precision and authority
# - Don't use pure black; navy-based canvas (#0B1D3A) maintains brand warmth
# - Don't add drop shadows — elevation via brightness-step and border
# - Don't make investment performance claims without disclaimer copy
---
