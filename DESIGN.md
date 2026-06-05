---
name: Cloud-Native Earth
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#bfc9c1'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8a938c'
  outline-variant: '#404943'
  surface-tint: '#95d4b3'
  primary: '#95d4b3'
  on-primary: '#003824'
  primary-container: '#2d6a4f'
  on-primary-container: '#a8e7c5'
  inverse-primary: '#2c694e'
  secondary: '#4de082'
  on-secondary: '#003919'
  secondary-container: '#00b55d'
  on-secondary-container: '#003e1c'
  tertiary: '#ffb3b3'
  on-tertiary: '#541f22'
  tertiary-container: '#8d4d4e'
  on-tertiary-container: '#ffcfce'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b1f0ce'
  primary-fixed-dim: '#95d4b3'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#0e5138'
  secondary-fixed: '#6dfe9c'
  secondary-fixed-dim: '#4de082'
  on-secondary-fixed: '#00210c'
  on-secondary-fixed-variant: '#005227'
  tertiary-fixed: '#ffdad9'
  tertiary-fixed-dim: '#ffb3b3'
  on-tertiary-fixed: '#390b0e'
  on-tertiary-fixed-variant: '#6f3537'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '400'
    lineHeight: 14px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  gutter-sm: 16px
  gutter-md: 24px
  margin-mobile: 16px
  margin-desktop: 32px
  max-width: 1440px
---

## Brand & Style

This design system is engineered for developer tools and high-performance cloud infrastructure platforms. It targets a technical audience—engineers, architects, and operators—who demand precision and clarity. 

The aesthetic is **Minimalist-Technical**, blending the rigorous structure of a developer environment with an organic, "earthy" resilience. It utilizes a **dark-mode-first** approach to reduce eye strain during long sessions while employing subtle depth through tonal layering rather than aggressive shadows. The emotional response is one of stability, groundedness, and high-velocity reliability.

## Colors

The palette shifts from sterile digital tones to a robust, forest-inspired spectrum. The **Primary** (#4ade80) serves as the high-visibility action color, optimized for dark backgrounds. The **Primary-Container** (#2d6a4f) acts as the foundation for interactive surfaces, ensuring sufficient contrast for nested content.

The system uses a monochromatic neutral scale based on deep charcoal to prevent the "pure black" smearing effect on OLED displays. All interactive states—hover, focus, and pressed—should utilize a 12% white overlay or a brightness shift toward the secondary green to indicate activity.

## Typography

The typography system relies on a dual-font strategy. **Geist** provides a clean, geometric sans-serif foundation for high-level UI and body copy, ensuring maximum readability and a modern technical feel. For data-dense elements, terminal outputs, and system labels, **JetBrains Mono** is utilized to provide the necessary character distinction (e.g., distinguishing '1', 'l', and 'I').

Headlines should maintain tight letter spacing to feel "locked in," while labels use increased tracking to improve scanability at small sizes.

## Layout & Spacing

This design system employs a **Fluid Grid** with a strict 4px baseline rhythm. Layouts are constructed on a 12-column grid for desktop environments, transitioning to a 4-column grid for mobile devices.

- **Desktop (1024px+):** 32px outer margins, 24px gutters.
- **Tablet (768px - 1023px):** 24px outer margins, 16px gutters.
- **Mobile (<767px):** 16px outer margins, 12px gutters.

Spacing between functional groups should follow a geometric progression (8px, 16px, 32px, 64px) to create a clear visual hierarchy.

## Elevation & Depth

Depth is established through **Tonal Layering** rather than physical shadows. In this dark theme, higher elevation levels are represented by lighter surface colors. 

- **Level 0 (Background):** #121212.
- **Level 1 (Cards/Sidebar):** #1e1e1e.
- **Level 2 (Modals/Popovers):** #2a2a2a.

To reinforce the technical aesthetic, use **Low-Contrast Outlines** (#3f4940) for card borders and input fields. This creates a crisp, architectural look that avoids the "fuzziness" of traditional drop shadows.

## Shapes

The shape language is **Soft (Level 1)**. This provides a subtle nod to organic forms (earthy) while maintaining the precision of a technical tool. 

Standard components like buttons and inputs use a 0.25rem radius. Large containers and dashboard cards use a 0.5rem (rounded-lg) radius to clearly define structural sections of the UI. This modest rounding ensures the interface feels approachable without losing its professional edge.

## Components

- **Buttons:** Primary buttons use the Forest Green background (#2d6a4f) with high-contrast text. Use a ghost variant with the 1px outline for secondary actions.
- **Input Fields:** Use a dark background (#1e1e1e) with a subtle bottom border or full outline. On focus, the outline should transition to the Primary Green (#4ade80) with a 2px stroke.
- **Chips/Badges:** For status indicators, use the Primary-Container color with a reduced opacity background and the Primary Green for text.
- **Cards:** No shadows. Use a subtle border (#3f4940) and a slightly lighter fill than the background to denote grouping.
- **Data Tables:** Use JetBrains Mono for cell data. Row hover states should use a subtle tint of the primary color at 4% opacity.