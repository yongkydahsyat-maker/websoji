---
name: "Soji Laundry — Design System"
description: "Clean, trustworthy light-mode design system for Soji Laundry Express 2 Jam in Solo, pairing forest green and warm cream brand accents with crisp sans-serif typography."
---

## Overview

Soji Laundry ("Sōji" meaning clean) is an express 2-hour laundry and pickup-delivery service in Solo (UMS & Gonilan area). The interface feels **fresh, reliable, and effortless** — combining generous breathing room, crisp elevated cards, and Soji's signature Forest Green (`#1E6F43`) with subtle warm cream (`#FBF3B5`) accents. Built strictly in **light mode** for daytime clarity and instant price/service scannability.

## Colors

Anchored on Soji Laundry's official Forest Green (`#1E6F43` as `primary-container` and `#00552F` as accessible `primary`), paired with crisp white (`#FFFFFF`) elevated cards over a soft botanical off-white surface (`#F7FAF4`), and a warm butter-cream (`#FBF3B5`) brand accent drawn from the Soji logo.

- **Primary & Primary Container:** Forest Green for primary CTAs, highlighted pricing card, and stats banner.
- **Brand Cream:** Warm `#FBF3B5` accent for subtle brand badges and highlights, paired with dark `#181D19` text.
- **WhatsApp Accent:** Deep teal-green `#128C7E` for the floating WhatsApp support action.

```yaml
colors:
  brand-green: "#1E6F43"
  on-brand-green: "#FFFFFF"
  brand-cream: "#FBF3B5"
  on-brand-cream: "#181D19"
  whatsapp: "#128C7E"
  on-whatsapp: "#121212"
  light:
    primary: "#00552F"
    on-primary: "#FFFFFF"
    primary-container: "#1E6F43"
    on-primary-container: "#9FEFB8"
    secondary: "#486550"
    on-secondary: "#FFFFFF"
    secondary-container: "#CAEBD0"
    on-secondary-container: "#4E6B56"
    tertiary: "#7B313B"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#994852"
    on-tertiary-container: "#FFD2D5"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7FAF4"
    on-background: "#181D19"
    surface: "#F7FAF4"
    surface-dim: "#D7DBD5"
    surface-bright: "#F7FAF4"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5EE"
    surface-container: "#EBEFE8"
    surface-container-high: "#E6E9E3"
    surface-container-highest: "#E0E4DD"
    on-surface: "#181D19"
    surface-variant: "#DBE5DA"
    on-surface-variant: "#3F4941"
    outline: "#6F7A70"
    outline-variant: "#BFC9BE"
    inverse-surface: "#2D312D"
    inverse-on-surface: "#EEF2EB"
    inverse-primary: "#89D7A2"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#89D7A2"
    on-primary: "#00391D"
    primary-container: "#1E6F43"
    on-primary-container: "#9FEFB8"
    secondary: "#AECEB5"
    on-secondary: "#1A3624"
    secondary-container: "#314D39"
    on-secondary-container: "#9DBDA4"
    tertiary: "#FFB2B9"
    on-tertiary: "#5B1823"
    tertiary-container: "#994852"
    on-tertiary-container: "#FFD2D5"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#101411"
    on-background: "#E0E4DD"
    surface: "#101411"
    surface-dim: "#101411"
    surface-bright: "#363A36"
    surface-container-lowest: "#0B0F0C"
    surface-container-low: "#181D19"
    surface-container: "#1C211D"
    surface-container-high: "#272B27"
    surface-container-highest: "#313632"
    on-surface: "#E0E4DD"
    surface-variant: "#3F4941"
    on-surface-variant: "#BFC9BE"
    outline: "#89938A"
    outline-variant: "#3F4941"
    inverse-surface: "#E0E4DD"
    inverse-on-surface: "#2D312D"
    inverse-primary: "#1A6C40"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

**Instrument Sans** brings clean geometric confidence to headlines, prices, and stats, paired with **Alata** for friendly, highly legible body copy and **Red Hat Mono** for tabular figures and step numbers. Every display/headline level above `32px` defines a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Instrument Sans"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Instrument Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Instrument Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Instrument Sans"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Instrument Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Alata"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0px
  body-md:
    fontFamily: "Alata"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Alata"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.75px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first landing page layout using a centered **Fixed-Max-Width Grid** (`max-w-6xl` / `1152px`) with generous `64px`–`80px` vertical section rhythm and `8px` base grid spacing. Multi-column grids (`2`, `3`, `4`, `5` columns) collapse cleanly to `1` or `2` columns on smaller viewports.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Clean **tonal layering** (`surface` `#F7FAF4` alternating with `surface-container-low` `#F1F5EE` and crisp `#FFFFFF` `surface-container-lowest` cards) combined with soft, diffused ambient shadows (`shadow-lg`, `shadow-sm`) and subtle `1px` `outline-variant` borders on secondary cards.

## Shapes

Friendly, approachable **pill buttons** (`rounded-full`) and **generously rounded cards** (`16px`–`24px`) that echo the soft, hygienic feel of fresh laundry.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, tactile transitions on hover and focus (`150ms` `ease-out`) using `transform`, `opacity`, and color changes only. No layout-shifting animations or decorative loops.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, practical, and reassuring in natural Indonesian ("Bersih, Rapi, Wangi — Siap dalam 2 Jam!"). Avoid stiff corporate jargon.
- **Capitalisation:** Title Case for headings and buttons; Sentence case for descriptions and testimonials.
- **Action labels:** Clear verb-first CTAs (`Pesan via WhatsApp`, `Lihat Semua Layanan`, `Pesan Sekarang`).
- **Numbers:** Indonesian Rupiah format (`Rp 5.000/kg`, `2 Jam`, `3 Km`) with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
