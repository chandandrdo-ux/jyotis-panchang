---
name: "GrahaSthiti — Vedic Ephemeris Design System"
description: "Warm rose-parchment and sacred maroon design system for an offline bilingual Vedic birth chart and planetary position mobile app."
---

## Overview

GrahaSthiti is an offline-first Vedic astrology and astronomical ephemeris mobile application built for accuracy and warmth. Its visual language pairs **rose-parchment** surfaces with **deep sacred maroon** and **temple gold** accents, evoking classical Indian Panchang manuscripts reimagined with crisp, modern mobile ergonomics.

## Colors

The palette uses a deep maroon (`primary`) for primary actions and focal headers, paired with a warm temple gold (`accent`) for celestial motifs, offline status indicators, and auspicious highlights, all resting on soft rose-parchment surfaces (`surface`).

```yaml
colors:
  accent: "#CA8A04"
  success: "#15803D"
  on-success: "#FFFFFF"
  light:
    primary: "#640023"
    on-primary: "#FFFFFF"
    primary-container: "#881337"
    on-primary-container: "#FFD9DD"
    secondary: "#8A4C57"
    on-secondary: "#FFFFFF"
    secondary-container: "#FDAFBA"
    on-secondary-container: "#531F2A"
    tertiary: "#422A00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#5F3F00"
    on-tertiary-container: "#FFBA46"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FDF8F6"
    on-background: "#26171B"
    surface: "#FDF8F6"
    surface-dim: "#EED3D8"
    surface-bright: "#FFF8F8"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0F2"
    surface-container: "#FFE8EC"
    surface-container-high: "#FDE1E6"
    surface-container-highest: "#F7DCE1"
    on-surface: "#26171B"
    surface-variant: "#FBDBDE"
    on-surface-variant: "#574144"
    outline: "#8A7174"
    outline-variant: "#DEBFC2"
    inverse-surface: "#3D2C30"
    inverse-on-surface: "#FFECEF"
```

## Typography

A bilingual typographic system supporting both Devanagari and Latin scripts seamlessly. **Rozha One** brings classical editorial weight to headlines and titles, **Noto Sans** ensures crisp bilingual legibility across form labels and descriptions, and **Fira Code** renders planetary degrees, coordinates, and LMT offsets with tabular precision.

```yaml
typography:
  display-lg:
    fontFamily: "Rozha One"
    fontSize: 40px
    fontWeight: 400
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Rozha One"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Rozha One"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
  headline-lg-mobile:
    fontFamily: "Rozha One"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 32px
  headline-md:
    fontFamily: "Rozha One"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
  title-lg:
    fontFamily: "Noto Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
  title-md:
    fontFamily: "Noto Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
  body-md:
    fontFamily: "Noto Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
  body-sm:
    fontFamily: "Noto Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
  label-lg:
    fontFamily: "Noto Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
  label-sm:
    fontFamily: "Noto Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
  mono-sm:
    fontFamily: "Fira Code"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
```

## Layout & Spacing

Mobile-first single-column fluid grid (`390px` viewport) with `16px` horizontal page margins and a strict `8px` spacing rhythm (`4px` half-step for micro-alignments).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Flat tonal layering conveys hierarchy without heavy drop shadows. Elevated cards sit on `surface-container-lowest` (`#FFFFFF`) with crisp `1.5px` `outline-variant` borders over a warm `background` (`#FDF8F6`), while recessed inputs and segmented controls use `surface-container-low`.

## Shapes

Crisp, structured geometry with `12px` card corners, `8px` input fields, and `9999px` pill badges and segmented toggles.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, grounded transitions that respect `prefers-reduced-motion`. Interactive controls respond within `150ms`, while bottom sheets and city-picker drawers enter smoothly over `250ms`.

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

Warm, respectful, and bilingual (Hindi + English). Labels pair concise English terms with Devanagari equivalents where helpful (e.g., *Birth Date / जन्म तिथि*). Actions use clear, outcome-oriented verbs (*Calculate Graha Position / ग्रह स्थिति देखें*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
