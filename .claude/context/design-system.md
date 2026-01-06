# Design System

This file documents the visual identity, design patterns, and component standards for this project. All agents should reference this file to maintain consistency across implementations.

> **Status:** 🚧 This design system will be established with the first component implementation.
>
> **Instructions for Implementer:** When creating the first component, document the complete visual system here. For subsequent components, follow the patterns documented below.

---

## Design Direction

**Style:** [To be established - e.g., Brutalist, Glassmorphic, Neo-morphic, Editorial, Retro-Modern, Industrial, Organic, or Custom]

**Key Characteristics:**
- [Characteristic 1]
- [Characteristic 2]
- [Characteristic 3]

**Visual Goals:**
- Original and distinctive (not generic Tailwind/Bootstrap)
- Professional and polished
- Consistent across all components
- Accessible (WCAG 2.1 AA minimum)

---

## Color Palette

### Primary Colors
```css
/* Primary */
--color-primary-50: [value]
--color-primary-100: [value]
--color-primary-500: [value]
--color-primary-600: [value]
--color-primary-900: [value]

/* Tailwind classes */
bg-primary-500
text-primary-600
border-primary-500
```

### Secondary Colors
```css
/* Secondary */
--color-secondary-50: [value]
--color-secondary-500: [value]
--color-secondary-600: [value]

/* Tailwind classes */
bg-secondary-500
text-secondary-600
```

### Neutral Colors
```css
/* Gray scale */
--color-gray-50: [value]
--color-gray-100: [value]
--color-gray-200: [value]
--color-gray-300: [value]
--color-gray-500: [value]
--color-gray-700: [value]
--color-gray-900: [value]
```

### Semantic Colors
```css
/* Success */
--color-success: [value]
--color-success-light: [value]
--color-success-dark: [value]

/* Error */
--color-error: [value]
--color-error-light: [value]
--color-error-dark: [value]

/* Warning */
--color-warning: [value]
--color-warning-light: [value]

/* Info */
--color-info: [value]
--color-info-light: [value]
```

### Accessibility Notes
- All text/background combinations meet 4.5:1 contrast minimum
- Large text meets 3:1 contrast minimum
- Interactive elements have clear focus states with 3:1 contrast

---

## Typography

### Font Families
```css
/* Headings */
--font-heading: [font-stack]
/* Example: 'Inter', system-ui, -apple-system, sans-serif */

/* Body */
--font-body: [font-stack]
/* Example: 'Inter', system-ui, -apple-system, sans-serif */

/* Monospace */
--font-mono: [font-stack]
/* Example: 'JetBrains Mono', 'Courier New', monospace */
```

### Type Scale
```css
/* Headings */
--text-xs: [size/line-height]    /* Tailwind: text-xs */
--text-sm: [size/line-height]    /* Tailwind: text-sm */
--text-base: [size/line-height]  /* Tailwind: text-base */
--text-lg: [size/line-height]    /* Tailwind: text-lg */
--text-xl: [size/line-height]    /* Tailwind: text-xl */
--text-2xl: [size/line-height]   /* Tailwind: text-2xl */
--text-3xl: [size/line-height]   /* Tailwind: text-3xl */
--text-4xl: [size/line-height]   /* Tailwind: text-4xl */
```

### Font Weights
- Light: 300
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

### Usage Patterns
```tsx
/* H1 - Page titles */
className="text-4xl font-bold text-gray-900"

/* H2 - Section headers */
className="text-3xl font-semibold text-gray-800"

/* H3 - Subsection headers */
className="text-2xl font-semibold text-gray-800"

/* Body text */
className="text-base text-gray-700"

/* Small text */
className="text-sm text-gray-600"

/* Labels */
className="text-sm font-medium text-gray-700"
```

---

## Spacing System

### Base Unit
- Base spacing unit: [value, e.g., 4px or 8px]

### Spacing Scale (Tailwind)
```
spacing-0:   0px
spacing-1:   4px (0.25rem)
spacing-2:   8px (0.5rem)
spacing-3:   12px (0.75rem)
spacing-4:   16px (1rem)
spacing-6:   24px (1.5rem)
spacing-8:   32px (2rem)
spacing-12:  48px (3rem)
spacing-16:  64px (4rem)
spacing-24:  96px (6rem)
```

### Component Spacing Patterns
```tsx
/* Card padding */
className="p-6 md:p-8"

/* Section spacing */
className="space-y-8"

/* Form field spacing */
className="space-y-4"

/* Button padding */
className="px-6 py-3"

/* Input padding */
className="px-4 py-2.5"
```

---

## Border & Radius

### Border Width
```css
--border-thin: 1px
--border-medium: 2px
--border-thick: 4px
```

### Border Radius
```css
--radius-sm: [value]    /* Small elements (badges, tags) */
--radius-md: [value]    /* Buttons, inputs */
--radius-lg: [value]    /* Cards, modals */
--radius-xl: [value]    /* Large containers */
--radius-full: 9999px   /* Pills, circular elements */
```

### Usage Patterns
```tsx
/* Buttons */
className="rounded-md border-2"

/* Cards */
className="rounded-lg border"

/* Inputs */
className="rounded-md border"

/* Pills */
className="rounded-full"
```

---

## Shadows & Elevation

### Shadow Scale
```css
/* Tailwind shadows */
shadow-sm:   [value]  /* Subtle elevation */
shadow:      [value]  /* Default elevation */
shadow-md:   [value]  /* Medium elevation */
shadow-lg:   [value]  /* High elevation */
shadow-xl:   [value]  /* Maximum elevation */
shadow-2xl:  [value]  /* Dramatic elevation */
```

### Usage Patterns
```tsx
/* Cards */
className="shadow-md hover:shadow-lg transition-shadow"

/* Dropdowns */
className="shadow-lg"

/* Modals */
className="shadow-2xl"

/* Floating action buttons */
className="shadow-lg hover:shadow-xl"
```

---

## Animation & Transitions

### Transition Durations
```css
--duration-fast: 150ms
--duration-normal: 300ms
--duration-slow: 500ms
```

### Easing Functions
```css
--ease-in: cubic-bezier(0.4, 0, 1, 1)
--ease-out: cubic-bezier(0, 0, 0.2, 1)
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1)
```

### Common Transitions
```tsx
/* Hover states */
className="transition-colors duration-200"

/* Shadow changes */
className="transition-shadow duration-300"

/* Transform animations */
className="transition-transform duration-200"

/* All properties */
className="transition-all duration-300"
```

### Respect User Preferences
```tsx
/* Always include reduced motion support */
className="transition-all motion-reduce:transition-none"
```

---

## Component Patterns

### Buttons

#### Primary Button
```tsx
<button className="[established pattern]">
  Label
</button>
```

#### Secondary Button
```tsx
<button className="[established pattern]">
  Label
</button>
```

#### States
- Default: [pattern]
- Hover: [pattern]
- Active: [pattern]
- Disabled: [pattern]
- Focus: [pattern with visible focus ring]

### Form Inputs

#### Text Input
```tsx
<input className="[established pattern]" />
```

#### States
- Default: [pattern]
- Focus: [pattern with clear focus indicator]
- Error: [pattern]
- Disabled: [pattern]

### Cards

#### Standard Card
```tsx
<div className="[established pattern]">
  {/* content */}
</div>
```

### Navigation

#### Navigation Pattern
[Document established navigation patterns]

### Modals/Dialogs

#### Modal Pattern
[Document established modal patterns]

---

## Accessibility Standards

### Focus Management
```tsx
/* Visible focus indicators */
className="focus:ring-2 focus:ring-primary-500 focus:ring-offset-2 focus:outline-none"

/* Focus-visible (keyboard only) */
className="focus-visible:ring-2 focus-visible:ring-primary-500"
```

### Color Contrast
- Normal text: 4.5:1 minimum
- Large text (18pt+): 3:1 minimum
- UI components: 3:1 minimum
- Test all combinations with a contrast checker

### Touch Targets
- Minimum size: 44px × 44px
- Comfortable spacing between interactive elements

### Keyboard Navigation
- All interactive elements must be keyboard accessible
- Logical tab order
- Clear focus indicators
- Escape key closes modals/dropdowns

### Screen Reader Support
```tsx
/* Use semantic HTML */
<button> not <div onClick>

/* Provide labels */
<label htmlFor="email">Email</label>
<input id="email" />

/* ARIA when needed */
<button aria-label="Close menu">
  <XIcon />
</button>

/* Live regions for dynamic content */
<div aria-live="polite" aria-atomic="true">
  {statusMessage}
</div>
```

---

## Responsive Breakpoints

### Tailwind Breakpoints
```
sm:  640px   /* Small devices */
md:  768px   /* Medium devices (tablets) */
lg:  1024px  /* Large devices (laptops) */
xl:  1280px  /* Extra large devices (desktops) */
2xl: 1536px  /* 2X large devices */
```

### Mobile-First Approach
Always design for mobile first, then enhance for larger screens:

```tsx
/* Mobile base, tablet override, desktop override */
className="text-sm md:text-base lg:text-lg"

/* Stack on mobile, side-by-side on desktop */
className="flex flex-col lg:flex-row"

/* Full width on mobile, constrained on desktop */
className="w-full lg:max-w-4xl"
```

---

## Component Checklist

When creating or updating components, verify:

### Visual Consistency
- [ ] Matches established color palette
- [ ] Uses documented typography scale
- [ ] Follows spacing patterns
- [ ] Applies consistent border/radius styles
- [ ] Uses appropriate shadows

### Responsive Design
- [ ] Works on mobile (320px+)
- [ ] Works on tablet (768px+)
- [ ] Works on desktop (1024px+)
- [ ] Text is readable at all sizes
- [ ] Touch targets are adequate on mobile

### Accessibility
- [ ] Color contrast meets WCAG 2.1 AA
- [ ] Keyboard navigation works
- [ ] Focus indicators are visible
- [ ] Screen reader compatible
- [ ] Respects prefers-reduced-motion

### Code Quality
- [ ] Uses Tailwind classes (not inline styles)
- [ ] Reuses existing patterns
- [ ] Documents new patterns if established
- [ ] Includes TypeScript types
- [ ] Handles error states

---

## Usage Instructions

### For First Component Implementation

When implementing the first component in this project:

1. **Establish the visual system** based on project requirements
2. **Document ALL decisions** in this file:
   - Choose and document the design direction
   - Define the complete color palette
   - Set typography patterns
   - Establish spacing, borders, shadows
   - Create animation standards
3. **Add the first component pattern** to the Component Patterns section
4. **Update the status** at the top of this file

### For Subsequent Components

When implementing additional components:

1. **Read this file first** - Understand established patterns
2. **Match existing patterns exactly** - Consistency is critical
3. **Reuse documented styles** - Don't reinvent unless necessary
4. **Document new patterns** - If you establish a new component type, add it here
5. **Update examples** - Add new usage examples as you discover them

### For UX Feature Designer

When creating UX specifications:

1. **Reference this file** for established visual identity
2. **Design within constraints** - Use documented colors, typography, spacing
3. **Extend thoughtfully** - New patterns should feel cohesive
4. **Update this file** - Document any new patterns you specify

---

## Notes

- This design system is a living document
- Update it as new patterns are established
- All agents should check this file before starting work
- Consistency is more important than perfection
- When in doubt, match existing patterns

---

**Last Updated:** [Date of last update]
**Updated By:** [Agent that made the update]
