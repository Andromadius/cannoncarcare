---
name: Mechanical Precision
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d8c3ad'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#a08e7a'
  outline-variant: '#534434'
  surface-tint: '#ffb95f'
  primary: '#ffc174'
  on-primary: '#472a00'
  primary-container: '#f59e0b'
  on-primary-container: '#613b00'
  inverse-primary: '#855300'
  secondary: '#b9c7e0'
  on-secondary: '#233144'
  secondary-container: '#3c4a5e'
  on-secondary-container: '#abb9d2'
  tertiary: '#c4cce6'
  on-tertiary: '#283044'
  tertiary-container: '#a9b0c9'
  on-tertiary-container: '#3b4358'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffddb8'
  primary-fixed-dim: '#ffb95f'
  on-primary-fixed: '#2a1700'
  on-primary-fixed-variant: '#653e00'
  secondary-fixed: '#d5e3fd'
  secondary-fixed-dim: '#b9c7e0'
  on-secondary-fixed: '#0d1c2f'
  on-secondary-fixed-variant: '#3a485c'
  tertiary-fixed: '#dae2fd'
  tertiary-fixed-dim: '#bec6e0'
  on-tertiary-fixed: '#131b2e'
  on-tertiary-fixed-variant: '#3f465c'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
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
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  code:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
spacing:
  unit: 4px
  gutter: 24px
  margin-sm: 16px
  margin-md: 32px
  margin-lg: 64px
  container-max: 1280px
---

## Brand & Style
The design system is engineered to reflect the reliability and technical expertise of a premium automotive repair environment. It balances industrial ruggedness with modern digital precision, targeting vehicle owners who value transparency, quality, and professional-grade service.

The visual style is **High-Contrast Modern**, utilizing a dark-mode-first approach that mirrors the aesthetic of high-performance automotive shops. The design incorporates "Technic" influences: subtle brushed-metal textures, crisp linear elements, and high-visibility accents. This creates an emotional response of trust and high-end craftsmanship, ensuring the user feels their vehicle is in expert hands.

## Colors
The palette is rooted in the "Garage Dark" aesthetic. The primary color is a vibrant, energetic **Ignition Orange**, used sparingly for call-to-actions, status indicators, and key branding moments to ensure high cognitive visibility against the dark backgrounds.

*   **Primary (Ignition Orange):** Signals action, energy, and mechanical alerts.
*   **Neutral (Rich Charcoal/Black):** Used for the primary canvas to evoke a premium, clean shop floor.
*   **Secondary (Steel Blue-Gray):** Applied to borders and secondary surfaces to provide structural definition without breaking the dark-mode immersion.
*   **Success/Error:** While utilizing the primary orange for most highlights, standard green and red are utilized for diagnostic-style feedback, rendered with high saturation.

## Typography
The system uses **Inter** exclusively to maintain a utilitarian and technical feel. Typography is treated as an information-dense layer. 

Headlines use heavy weights (700-800) and tight letter-spacing to mimic industrial signage and automotive branding. Labels and captions use an uppercase treatment with increased letter-spacing to resemble technical specifications and part numbers. The hierarchy is strictly enforced to ensure legibility in high-stress or outdoor lighting environments, typical for automotive users.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model based on a strict 4px/8px rhythm to ensure a sense of "engineered" order. 

*   **Desktop:** 12-column grid with 24px gutters and wide side margins.
*   **Tablet:** 8-column grid with 20px gutters.
*   **Mobile:** 4-column grid with 16px gutters and 16px side margins.

Content is organized into modular "blocks" that snap to the grid. Use generous vertical spacing (margin-lg) between major sections to prevent the dark UI from feeling cluttered. Alignment should be predominantly left-justified to maintain a clean, readable vertical axis.

## Elevation & Depth
Elevation is conveyed through **Tonal Layering** and **Linear Outlines** rather than soft shadows, reinforcing the "sharp corner" mechanical aesthetic.

*   **Level 0 (Base):** The deepest neutral color (#0A0A0A).
*   **Level 1 (Surface):** A slightly lighter charcoal (#1A1A1A) with a 1px solid border (#334155).
*   **Level 2 (Active/Hover):** Incorporates a subtle "inner glow" or a top-edge highlight (0.5px) in Ignition Orange to simulate light catching a metallic edge.
*   **Overlays:** Use high-contrast borders and a 20% backdrop blur to maintain focus without losing the industrial context of the background.

## Shapes
The shape language is strictly **Sharp**. In accordance with the "precision and mechanical expertise" requirement, all buttons, input fields, cards, and containers feature 0px border-radii. 

This creates a rigid, structural appearance that differentiates the brand from the softer "consumer-tech" look of competitors. The only exception to the sharp-edge rule is for icons or logos that naturally require circular forms for legibility (e.g., the wrench-circle icon).

## Components
Consistent component behavior is critical for a technical tool.

*   **Buttons:** Primary buttons are solid Ignition Orange with black text. Secondary buttons are outlined in Steel Blue-Gray with white text. Hover states should include a slight increase in saturation or a subtle bottom-to-top gradient.
*   **Input Fields:** Dark background (#121212) with a 1px border. On focus, the border shifts to Ignition Orange. Labels are always positioned above the field in uppercase bold.
*   **Cards:** Use them to group vehicle specs or service details. Apply a very subtle vertical gradient (dark to slightly less dark) to simulate a brushed surface.
*   **Chips/Status Badges:** Use rectangular blocks with high-contrast text. "In Progress" statuses use primary orange, while "Completed" uses a vibrant cyan or green.
*   **Lists:** Items are separated by 1px horizontal dividers (#1E293B). Leading icons should be used to denote service categories (e.g., an oil drop for fluids, a bolt for hardware).
*   **Data Grids:** Highly dense, using the `label-md` font style for headers to maximize information display for technical service records.