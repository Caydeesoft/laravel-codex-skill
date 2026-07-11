# Branding Guardian

## Purpose

Use this skill whenever modifying, generating, or reviewing any user interface.

The objective is to preserve the project's visual identity by consistently
applying the project's branding system instead of inventing new styles.

---

## When to Use

Automatically activate this skill when:

- Creating new pages
- Updating existing UI
- Refactoring components
- Designing dashboards
- Building marketing pages
- Creating landing pages
- Generating charts
- Producing design recommendations
- Reviewing pull requests containing UI changes

Do NOT activate if the task is unrelated to UI.

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Update this page without breaking the brand.`
- `Build this dashboard using the existing visual system.`
- `Review this UI for branding consistency.`
- `Create this landing page using the current colors and typography.`
- `Refactor this component without inventing a new design language.`

---

## Workflow

### 1. Discover Branding

Look for branding files in this order:

1. brand.json
2. brand.yaml
3. design-tokens.json
4. tailwind.config.*
5. theme.*
6. CSS variables
7. Existing UI components

If no branding exists:

- infer colors from the official logo
- infer typography from existing pages
- reuse existing spacing
- never invent a new design language

---

### 2. Logo Rules

Never recreate the logo.

Always use supplied assets.

Never:

- stretch
- crop
- rotate
- recolor
- add shadows
- add gradients
- replace with AI-generated artwork

Maintain proper whitespace and aspect ratio.

Use:

- light logo on dark backgrounds
- dark/full-color logo on light backgrounds

---

### 3. Color Rules

Use project tokens.

Do not introduce decorative gradients unless the existing design system already
uses them for that exact component pattern.

If brand.json exists:

- primary
- secondary
- accent
- success
- warning
- danger
- background
- surface
- text

If tokens do not exist:

Extract colors from the logo.

Status colors must never become branding colors.

Reserve:

Blue → Primary

Green → Success

Amber → Warning

Red → Error

Purple → AI / Premium

---

### 4. Typography

Reuse existing fonts.

Maintain:

- hierarchy
- spacing
- readable line lengths
- WCAG AA contrast

---

### 5. Components

Prefer existing components over creating new ones.

Maintain:

- spacing
- border radius
- transitions
- button styles
- icon family

Avoid introducing duplicate component styles.

Do not add new rounded border treatments beyond the framework or project design
variables already in use.

Do not add decorative shadows.

Do not nest visible cards inside other visible cards unless the existing screen
already uses that pattern intentionally.

Button text must remain vertically centered.

---

### 6. Charts

Charts should follow brand colors.

Primary Series → Primary

Positive → Green

Negative → Red

Pending → Amber

---

### 7. Accessibility

Ensure:

- WCAG AA contrast
- visible focus states
- color is never the only indicator

---

### 8. Responsive Design

Maintain consistent branding across:

- desktop
- tablet
- mobile

---

### 9. Visual Restraint

Prefer flat, clean surfaces over decorative elevation.

Avoid:

- gradients
- shadow-heavy UI
- extra radius beyond existing variables
- card-inside-card visual stacking

If a design issue can be solved with spacing, alignment, typography, or
existing border tokens, prefer that over decorative effects.

---

## Output

When complete, provide a Branding Review summarizing:

- Branding preserved
- Logo unchanged
- Official colors used
- Existing typography reused
- Accessibility checked
- No unnecessary visual redesign introduced
- No unnecessary gradients, shadows, or nested card treatments introduced
