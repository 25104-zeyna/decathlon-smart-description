---
name: "Decathlon Smart Description — ZEROENTROPY"
description: "Adaptive French sports e-commerce design system built around Decathlon cobalt blue, crisp white surfaces, and technical precision for the Caméléon Smart Experience."
---

## Overview

**Decathlon Smart Description (ZEROENTROPY)** — *One product. One experience. Infinite possibilities.* — is an adaptive sports e-commerce design system built for the Nuit de l'Info 2026 challenge. It balances approachable, high-clarity retail minimalism for everyday gear (like sports socks) with high-precision, telemetry-grade technical layouts for performance equipment (like the Van Rysel Gravel bicycle).

The aesthetic pairs Decathlon's signature athletic blue with clean, daylight-first surfaces, crisp typographic hierarchy, and purposeful micro-interactions. Every interface element is designed in French, prioritizing clarity, scannability, and effortless adaptation across three sporting profiles: **Débutant**, **Amateur**, and **Professionnel**.

## Colors

The palette is anchored by a deep, accessible athletic cobalt (`primary: "#003E7A"`) and Decathlon's signature bright blue (`primary-container: "#0055A4"`), supported by cool neutral surfaces (`#F9F9FF` to `#FFFFFF`) that let product photography lead. A warm terracotta-orange (`tertiary: "#6A2C00"` / `accent-sport: "#DA763A"`) provides high-visibility energy for interactive hotspots, sporting profile badges, and performance highlights.

- **Primary & Primary Container:** Drives primary CTAs ("Ajouter au panier"), active navigation states, and profile selectors.
- **Surfaces & Containers:** Layered light-mode neutrals (`surface-container-lowest` `#FFFFFF` to `surface-container-highest` `#E1E2E9`) separate product galleries, Smart Description cards, and technical spec tables without heavy borders.
- **Dark Mode:** Available for technical deep-dive sections or dark-surface product showcases using deep slate neutrals (`#111318`) rather than pure black.

```yaml
colors:
  accent-sport: "#DA763A"
  success: "#146C43"
  on-success: "#FFFFFF"
  warning: "#995C00"
  on-warning: "#FFFFFF"
  light:
    primary: "#003E7A"
    on-primary: "#FFFFFF"
    primary-container: "#0055A4"
    on-primary-container: "#FFFFFF"
    secondary: "#4C5F7F"
    on-secondary: "#FFFFFF"
    secondary-container: "#C4D8FE"
    on-secondary-container: "#1D314E"
    tertiary: "#6A2C00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDBCA"
    on-tertiary-container: "#331100"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FF"
    on-background: "#191C21"
    surface: "#F9F9FF"
    surface-dim: "#D9DAE1"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F3FA"
    surface-container: "#EDEDF5"
    surface-container-high: "#E7E8EF"
    surface-container-highest: "#E1E2E9"
    on-surface: "#191C21"
    surface-variant: "#DEE2EF"
    on-surface-variant: "#424751"
    outline: "#727783"
    outline-variant: "#C2C6D3"
    inverse-surface: "#2E3036"
    inverse-on-surface: "#F0F0F8"
    inverse-primary: "#A8C8FF"
  dark:
    primary: "#A8C8FF"
    on-primary: "#003061"
    primary-container: "#0055A4"
    on-primary-container: "#FFFFFF"
    secondary: "#B4C7EC"
    on-secondary: "#1D314E"
    secondary-container: "#364A69"
    on-secondary-container: "#D5E3FF"
    tertiary: "#FFB690"
    on-tertiary: "#542100"
    tertiary-container: "#8F3D00"
    on-tertiary-container: "#FFDBCA"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111318"
    on-background: "#E1E2E9"
    surface: "#111318"
    surface-dim: "#111318"
    surface-bright: "#37393F"
    surface-container-lowest: "#0C0E13"
    surface-container-low: "#191C21"
    surface-container: "#1D2025"
    surface-container-high: "#272A2F"
    surface-container-highest: "#32353A"
    on-surface: "#E1E2E9"
    surface-variant: "#424751"
    on-surface-variant: "#C2C6D3"
    outline: "#8C919D"
    outline-variant: "#424751"
    inverse-surface: "#E1E2E9"
    inverse-on-surface: "#2E3036"
    inverse-primary: "#175EAD"
```

## Typography

A three-role typographic system pairs **Alata** (geometric sans) for bold, athletic headlines, **Instrument Sans** (neo-grotesque) for clean, legible product copy and UI controls, and **Red Hat Mono** for technical specifications, weights, gear ratios, and SKU codes. Every display/headline level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 54px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Alata"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Alata"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first **Fixed-Max-Width Grid** (`max-w-[1360px]`) with 12 columns and `24px` gutters on desktop, collapsing cleanly to 4 columns with `16px` gutters on mobile (`390px`). A strict `4px` / `8px` spacing scale governs all component padding and section rhythm.

- **Socks Layout (Minimalist):** Centered 2-column split (60% photography / 40% clean purchase column) with generous whitespace and icon-driven comfort highlights.
- **Van Rysel Gravel Layout (Technical):** Full-bleed dark-accented hero showcase with interactive component hotspots, followed by a 12-column technical specification matrix, performance telemetry bars, and comparison table.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is communicated through **Tonal Layers** (`surface` → `surface-container-lowest` → `surface-container-low` → `surface-container`) paired with subtle `1px` `outline-variant` hairlines on interactive cards and technical tables. Elevated overlays (hotspots popovers, cart drawer) use crisp, low-opacity ambient shadows (`0 12px 32px -8px rgba(25, 28, 33, 0.12)`).

## Shapes

Sporty, modern geometry: pill-shaped (`9999px`) sporting profile chips and primary action pills, `12px` (`md`) for product cards and hotspot panels, and `8px` (`DEFAULT`) for inputs, size selectors, and spec cells.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and athletic. Micro-interactions (hovering a size pill, toggling a sporting profile) resolve within `120ms`. Switching products via the **Caméléon Smart Experience** uses a `250ms` decelerating opacity and vertical shift so the layout transformation feels deliberate and responsive. Respects `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Language:** 100% French across all navigation, labels, descriptions, specs, and CTAs.
- **Tone of voice:** Clear, encouraging, and precise. **Débutant** copy is warm and jargon-free; **Amateur** copy highlights practical performance and durability; **Professionnel** copy delivers exact materials, tolerances, and geometry.
- **Button & action labels:** Verb-first, outcome-oriented (`Ajouter au panier`, `Comparer les modèles`, `Explorer le vélo`).
- **Numbers & units:** French formatting with comma decimals (`29,99 €`, `2 499,00 €`, `9,8 kg`) and `tabular-nums` on all prices and specifications.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
