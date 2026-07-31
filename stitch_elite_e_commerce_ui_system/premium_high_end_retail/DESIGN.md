---
name: Premium High-End Retail
colors:
  surface: '#f9f9ff'
  surface-dim: '#d3daea'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eefe'
  surface-container-high: '#e2e8f8'
  surface-container-highest: '#dce2f3'
  on-surface: '#151c27'
  on-surface-variant: '#434655'
  inverse-surface: '#2a313d'
  inverse-on-surface: '#ebf1ff'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#565e74'
  on-secondary: '#ffffff'
  secondary-container: '#dae2fd'
  on-secondary-container: '#5c647a'
  tertiary: '#006242'
  on-tertiary: '#ffffff'
  tertiary-container: '#007d55'
  on-tertiary-container: '#bdffdb'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#f9f9ff'
  on-background: '#151c27'
  surface-variant: '#dce2f3'
typography:
  display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is engineered for a premium e-commerce experience, prioritizing clarity, prestige, and effortless navigation. It targets a discerning audience that values quality over quantity, evoking a sense of reliability and modern luxury.

The aesthetic merges **Minimalism** with subtle **Glassmorphism**. It utilizes expansive white space, precise 8px-based spacing, and soft, layered depth to create a sophisticated interface reminiscent of leading technology and design-centric platforms. The interface feels light, airy, and responsive, with tactile elements that respond predictably to user interaction.

## Colors
The palette is rooted in a "Royal Blue" primary that signals trust and action, supported by "Deep Slate" for strong structural elements. "Emerald" serves as a high-visibility accent for success states and primary conversion paths (e.g., checkout).

In **Dark Mode**, the background shifts to a deep ink-black to maintain contrast ratios, while surfaces use a slightly lighter slate to preserve the layered depth effect. Vibrant colors are slightly desaturated in dark mode to ensure comfortable viewing and accessibility.

## Typography
This design system utilizes **Inter** exclusively to achieve a clean, systematic look. The hierarchy is established through dramatic weight shifts—using bold/700 for headings to create an authoritative "editorial" feel. 

Body text utilizes a generous 1.5x–1.6x line height to maximize legibility during long-form product descriptions. Tight letter spacing is applied to larger display types to keep the visual footprint compact and modern.

## Layout & Spacing
The system is built on an **8px grid**. All padding, margins, and component heights must be multiples of 8. 

- **Desktop:** 12-column fluid grid with a 1280px max-width container. 24px gutters.
- **Tablet:** 8-column fluid grid. 16px margins.
- **Mobile:** 4-column fluid grid. 16px margins. 

Vertical rhythm is strictly maintained using the `md` (24px) spacing unit for most content blocks and `lg` (40px) for section headers.

## Elevation & Depth
Depth is created through a combination of tonal layering and soft, multi-layered shadows.

1.  **Level 0 (Base):** The #F8FAFC background.
2.  **Level 1 (Surface):** The white cards/containers. Use a very soft shadow: `0px 4px 20px rgba(0, 0, 0, 0.05)`.
3.  **Level 2 (Interactive):** Hover states and dropdowns. Use a more pronounced shadow: `0px 10px 30px rgba(0, 0, 0, 0.1)`.
4.  **Glassmorphism (Overlays):** For navigation bars and modals, use a background blur of 12px with a 70% opacity white fill (or 70% slate fill in dark mode) and a 1px inner border.

## Shapes
A consistent 16px (`rounded-lg`) corner radius is applied to all primary cards, buttons, and input fields. This high degree of roundedness communicates friendliness and modern accessibility. Smaller internal elements like tags or checkboxes may scale down to 4px-8px to maintain visual balance within larger containers.

## Components
- **Buttons:** Primary buttons use a solid Royal Blue fill with white text. Secondary buttons use a subtle Slate ghost-style or border. Height is fixed at 48px for primary actions to ensure a large touch target.
- **Inputs:** Fields use a 1px border (#E5E7EB). On focus, the border transitions to Royal Blue with a subtle 4px outer glow.
- **Cards:** Product cards use the Level 1 shadow and 16px radius. Images should have a 0.5px inner stroke to ensure they don't bleed into white backgrounds.
- **Chips/Badges:** Small, Pill-shaped (32px radius) with low-contrast background fills (e.g., 10% opacity of the category color).
- **Glass Nav:** Sticky headers use `backdrop-filter: blur(12px)` and a bottom border of 1px to create a premium "floating" feel as the user scrolls.