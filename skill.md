---
name: design-zaylamonroe-framer-website
description: Design system extracted from Zayla (https://zaylamonroe.framer.website/). Use when building UI that should match this brand's visual identity.
triggers:
  - "Zayla"
  - "zaylamonroe-framer-website"
  - "design like Zayla"
  - "Zayla風"
source: https://zaylamonroe.framer.website/
extractedAt: 2026-04-27T17:42:58.263Z
tags: ["light", "rounded", "accented", "bold-typography", "sans-serif"]
---
# Design System Inspired by Zayla

> Auto-extracted from `https://zaylamonroe.framer.website/` on 2026-04-27

## 1. Visual Theme & Atmosphere

Friendly, approachable design with rounded shapes and generous whitespace.

The hero section leads with "Zayla Monroe".

**Key Characteristics:**
- Poppins as the heading font (custom web font loaded via @font-face)
- sans-serif as the body font for all running text
- Heading weight 700, letter-spacing -20.0064px
- Light/white background (#fd321c) as the primary canvas
- Primary accent `#cc0000` used for CTAs and brand highlights
- 4 shadow level(s) detected — standard shadows
- Rounded corners (10px+) creating a friendly, approachable feel
- Tags: light, rounded, accented, bold-typography, sans-serif

## 2. Color Palette & Roles

### Primary
- **Primary Accent** (`#cc0000`) · `--color-primary`: Brand color, CTA backgrounds, link text, interactive highlights.
- **Background** (`#fd321c`) · `--color-bg`: Page background, primary canvas.
- **Background Secondary** (`#121212`) · `--color-bg-secondary`: Cards, surfaces, alternating sections.

### Text
- **Text Primary** (`#000000`) · `--color-text`: Headings and body text.
- **Text Secondary** (`#999999`) · `--color-text-secondary`: Muted text, captions, placeholders.

### Borders & Surfaces
- **Border** (`#2d2d2d`) · `--color-border`: Dividers, outlines, input borders.

### Full Extracted Palette

| # | Hex | CSS Variable | Role | Area | Contrast |
|---|---|---|---|---|---|
| 1 | `#2d2d2d` | `--palette-1` | badge | large | text-light |
| 2 | `#121212` | `--palette-2` | block | large | text-light |
| 3 | `#000000` | `--palette-3` | section | large | text-light |
| 4 | `#fd321c` | `--palette-4` | badge | medium | text-light |
| 5 | `#ffffff` | `--palette-5` | button | medium | text-dark |
| 6 | `#cc0000` | `--palette-6` | button | small | text-light |
| 7 | `#0000ee` | `--palette-7` | text-accent | small | text-light |
| 8 | `#1f1f1f` | `--palette-8` | badge | small | text-light |

## 3. Typography Rules

- **Heading Font:** `Poppins` (web font)
- **Body Font:** `sans-serif`, sans-serif

### Type Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing |
|---|---|---|---|---|---|
| H1 | Poppins | 250.08px | 700 | 250.08px | -20.0064px |
| H2 | Poppins | 120px | 700 | 102px | -6px |
| H3 | Poppins | 72px | 700 | 61.2px | -2.16px |
| H4 | Poppins | 44px | 600 | 44px | -1.76px |
| Body | Inter | 14px | 500 | 16.8px | -0.7px |

### Type Scale

| Token | Size | Suggested Usage |
|---|---|---|
| Display | `250.08px` | headings |
| H1 | `120px` | headings |
| H2 | `72px` | headings |
| H3 | `44px` | headings |
| H4 | `30.08px` | headings |
| Body L | `18.08px` | body / supporting text |
| Body | `16px` | body / supporting text |
| Small | `14.08px` | body / supporting text |
| XS | `14px` | body / supporting text |
| Caption | `12px` | body / supporting text |

## 4. Component Stylings

### Primary Button

```css
.btn-primary {
  background: transparent;
  color: #0000ee;
  border-radius: 6px;
  padding: 18px 32px;
  font-size: 12px;
  font-weight: 400;
  border: none;
  cursor: pointer;
}
```

### Ghost Button

```css
.btn-ghost {
  background: transparent;
  color: #ffffff;
  border-radius: 0px;
  padding: 0px 0px;
  font-size: 44px;
  font-weight: 700;
  border: none;
  cursor: pointer;
}
```

## 5. Layout Principles

- **Base spacing unit:** `30px` — use multiples (60px, 90px, 120px, etc.)

### Spacing Scale (extracted from real elements)

| Token | Value | Role |
|---|---|---|
| spacing-1 | `30px` | card |
| spacing-2 | `18px` | element |
| spacing-3 | `50px` | card |
| spacing-4 | `20px` | element |
| spacing-5 | `150px` | section |
| spacing-6 | `160px` | section |

### Border Radius Scale

| Token | Value | Element |
|---|---|---|
| radius-button | `10px` | button |
| radius-pill | `100px` | pill |
| radius-button | `6px` | button |
| radius-button | `13px` | button |
| radius-button | `8px` | button |
| radius-button | `11px` | button |

## 6. Depth & Elevation

| Level | Shadow | Usage |
|---|---|---|
| Low | `rgb(0, 0, 0) 0px 0px 0px 1px inset` | Cards, subtle elevation |
| High | `rgba(0, 0, 0, 0.15) 0px 10px 20px 0px` | Modals, floating elements |
| Deep | `rgba(255, 94, 39, 0.5) 0px 0px 100px 0px` | Hero sections, deep layers |
| Deep | `rgba(0, 0, 0, 0.17) 0px 0.602187px 1.56569px -1.5px, rgba(0, 0, 0, 0.14) 0px 2.2...` | Hero sections, deep layers |

> **Note:** This site uses chromatic (color-tinted) shadows rather than pure black — this is a deliberate brand choice that adds warmth to elevation.

## 7. Do's and Don'ts

### Do
- Use `#fd321c` as the primary background color
- Use `Poppins` for all headings and `sans-serif` for body text
- Use `#cc0000` as the single dominant accent/CTA color
- Maintain `30px` as the base spacing unit — all gaps should be multiples
- Use rounded corners (`10px`+) consistently for all interactive elements
- Make headlines large and bold — typography is the hero element
- Apply the shadow system for elevation — use the extracted shadow values
- Use weight 700 for headings to match the brand's typographic voice

### Don't
- Don't use colors outside the extracted palette without justification
- Don't substitute Poppins/sans-serif with generic alternatives
- Don't use irregular spacing — stick to 30px grid
- Don't use dark/black backgrounds — this is a light-themed design
- Don't use sharp corners — they feel hostile in this rounded design language
- Don't use pure black (#000000) for text — use `#000000` instead
- Don't add decorative elements not present in the original design — no badges, ribbons, banners, or ornaments unless the source site uses them
- Don't invent UI patterns the source site doesn't have — if the original has no NEW badge, don't add one just because a red is in the palette

## 8. Responsive Behavior

| Breakpoint | Width | Notes |
|---|---|---|
| Mobile | < 640px | Single column, stack sections, reduce font sizes ~80% |
| Tablet | 640–1024px | 2-column where appropriate, maintain spacing ratios |
| Desktop | 1024–1440px | Full layout as designed |
| Wide | > 1440px | Max-width container, center content |

- Touch targets: minimum 44×44px on mobile
- Maintain 30px base unit across breakpoints — only scale multipliers

## 9. Agent Prompt Guide

### Quick Color Reference

```
Background:  #fd321c
Text:        #000000
Accent:      #cc0000
Border:      #2d2d2d
```

### Example Prompts

1. "Build a hero section with a `#fd321c` background, `Poppins` heading in `#000000`, and a `#cc0000` CTA button."
2. "Create a pricing card using background `#121212`, border `#2d2d2d`, `sans-serif` for text, and 90px padding."
3. "Design a navigation bar — `#fd321c` background, `#000000` links, `#cc0000` for active state."
4. "Build a feature grid with 3 columns, 90px gap, each card using the card component style."
5. "Create a footer with `#000000` background, `#fd321c` text, and 60px padding."

### Iteration Guide

1. Start with layout structure (sections, grid, spacing)
2. Apply colors from the palette — background first, then text, then accents
3. Set typography — font families, sizes from the type scale, weights
4. Add components — buttons, cards, inputs using the specs above
5. Apply border-radius consistently across all elements
6. Add shadows for depth — use the extracted shadow values, not defaults
7. Check responsive behavior — test mobile and tablet layouts
8. Final pass — verify all colors match, spacing is consistent, fonts are correct
