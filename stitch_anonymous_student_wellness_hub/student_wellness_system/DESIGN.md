---
name: Student Wellness System
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#3f4948'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#6f7978'
  outline-variant: '#bec9c8'
  surface-tint: '#1c6968'
  primary: '#186665'
  on-primary: '#ffffff'
  primary-container: '#387f7e'
  on-primary-container: '#f3fffe'
  inverse-primary: '#8dd3d1'
  secondary: '#4a6549'
  on-secondary: '#ffffff'
  secondary-container: '#ccebc7'
  on-secondary-container: '#506b4f'
  tertiary: '#4e5c79'
  on-tertiary: '#ffffff'
  tertiary-container: '#677592'
  on-tertiary-container: '#fefcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a9efed'
  primary-fixed-dim: '#8dd3d1'
  on-primary-fixed: '#002020'
  on-primary-fixed-variant: '#00504f'
  secondary-fixed: '#ccebc7'
  secondary-fixed-dim: '#b0cfad'
  on-secondary-fixed: '#07200b'
  on-secondary-fixed-variant: '#334d33'
  tertiary-fixed: '#d7e2ff'
  tertiary-fixed-dim: '#b9c7e8'
  on-tertiary-fixed: '#0c1b35'
  on-tertiary-fixed-variant: '#394762'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-padding-mobile: 20px
  container-padding-desktop: 40px
  gutter: 24px
  section-gap: 64px
  element-gap: 16px
---

## Brand & Style

The design system is engineered to bridge the gap between institutional reliability and peer-level accessibility. It targets university students navigating high-stress environments, requiring a UI that feels like a "digital sanctuary." 

The style is a blend of **Soft Minimalism** and **Organic Modernism**. By moving away from rigid grids and clinical white spaces, the system utilizes warm tones and fluid shapes to reduce the "medical" stigma often associated with mental health platforms. The emotional goal is to evoke a sense of being heard, protected, and empowered. 

Key principles include:
- **Approachability:** Using soft geometry to appear non-threatening.
- **Clarity:** Stripping away non-essential UI noise to accommodate users experiencing cognitive fatigue or anxiety.
- **Stability:** Leveraging deep, grounded colors for interactive elements to signify professional-grade support.

## Colors

The palette is rooted in "Biophilic Design"—using colors found in nature to lower cortisol levels.

- **Primary (Soft Teal):** Used for primary actions and brand moments. It balances the energy of blue with the growth associated with green.
- **Secondary (Sage Green):** Applied to success states, progress indicators, and decorative organic elements. It represents personal development.
- **Tertiary (Deep Navy):** Reserved for high-contrast typography and critical interactive components (like "Call" buttons) to establish authority and trust.
- **Surface (Warm Cream):** The global background color. This reduces eye strain and eliminates the sterile, "hospital-like" feel of #FFFFFF.
- **Accent (Warm Sand):** Used sparingly for secondary containers to add a layer of human warmth.

## Typography

This design system uses **Plus Jakarta Sans** for headings to inject a youthful, modern energy with its slightly rounded terminals and open apertures. For long-form reading and functional labels, **Inter** is utilized for its exceptional legibility and systematic rigor.

- **Headlines:** Should always use tighter letter-spacing to feel "contained" and intentional.
- **Body Text:** Uses a generous line height (1.5x+) to ensure that users in distress can easily scan information without feeling overwhelmed.
- **Hierarchy:** Use Deep Navy for headlines and a slightly desaturated version of Navy (60% opacity) for body text to maintain a soft visual contrast.

## Layout & Spacing

The layout philosophy is **Generous and Breathable**. We avoid dense information clusters. 

- **Grid:** A 12-column fluid grid for desktop and a 4-column grid for mobile.
- **Margins:** Wider than average margins (20px-40px) are used to "center" the user's focus and provide a sense of calm through whitespace.
- **Rhythm:** An 8px linear scale is used for all padding and margins. Vertical rhythm should prioritize large gaps (section-gap) between different content types to prevent cognitive overload.
- **Alignment:** Content is primarily left-aligned for readability, but "Hero" moments for mood tracking or affirmations may be center-aligned to create a focal point.

## Elevation & Depth

To maintain the "Safe" feeling, this design system avoids harsh, dark shadows. Instead, it uses **Ambient Depth**:

- **Surface Tiers:** Containers use a subtle shift in hue (e.g., from Warm Cream to a slightly more saturated Sand) rather than just a shadow to indicate hierarchy.
- **Soft Shadows:** When used, shadows are tinted with the Primary Teal color at very low opacity (5-10%) and have a large blur radius (20px+). This makes elements feel like they are "floating softly" rather than sitting heavy on the page.
- **Glassmorphism:** Used sparingly for navigation bars and modal overlays to maintain context of the underlying "safe" space while focusing on a specific task. Use a high backdrop-blur (12px) and a thin, low-contrast white border.

## Shapes

The shape language is the core of the "Accessible and Youthful" identity. 

- **Primary Radii:** Buttons and input fields use `rounded-lg` (16px) or `rounded-xl` (24px) to avoid sharp points.
- **Organic Motifs:** Large, non-functional background blobs in Sage and Teal should be used to break up the linear nature of the web. These should have irregular, hand-drawn-like border-radii (e.g., 60% 40% 30% 70% / 60% 30% 70% 40%).
- **Interactive Elements:** Cards should have a consistent 24px corner radius to feel soft to the touch.

## Components

### Buttons
- **Primary:** Filled Soft Teal with white text. High roundedness (pill-shaped). 
- **Secondary:** Outlined in Sage Green with a 2px stroke.
- **Interactions:** Subtle scale-down effect (0.98) on click to provide tactile feedback.

### Cards
- Backgrounds should be pure white or a very pale Sage tint. 
- No borders; use the Ambient Shadow defined in the Elevation section.
- Content inside cards should have at least 24px of internal padding.

### Input Fields
- Use the Warm Sand color for the background of the input to distinguish from the Cream page background.
- Focus states should use a 2px Sage Green ring.
- Labels are always visible (not floating) to reduce the memory load for the user.

### Chips/Tags
- Used for mood selection or topic interests. 
- High roundedness (pill-shaped). 
- Selected state: Primary Teal background. Unselected: Soft Sand background.

### Progress Indicators
- For "Growth Tracking," use thick, rounded lines in Sage Green. Avoid "percent-complete" text which can feel like academic pressure; use "You're making progress" or organic icons instead.

### Emergency Toggle
- A persistent, high-contrast (Deep Navy) floating action button or top-bar element for "Immediate Help," ensuring it is always accessible but visually distinct from the "Calm" areas.