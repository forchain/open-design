---
name: design-system-inspired-by-coinbase
description: Use this design system to build clean blue fintech web artifacts with Coinbase-inspired typography, spacing, and component posture.
version: 2026-07-10.ai-optimized
---

# Design System Inspired by Coinbase

Use this skill when creating or revising HTML artifacts in this project.

## Source Of Truth

1. Read `DESIGN.md`.
2. Use `system/tokens.registered.css` for strict brand output.
3. Use `BRAND.md` for voice, component posture, and asset constraints.
4. Use `system/starter.html` as the starter implementation pattern.

## Non-Negotiables

- Do not fabricate logos or brand marks.
- Do not introduce colors outside the registered palette unless the user explicitly approves a palette expansion.
- Use 8px radius for standard UI and 56px radius for primary CTA pills.
- Use the registered display and body font stacks with fallbacks.
- Keep accent blue sparse.
- Keep product UIs dense, calm, and operational.
- Do not ship fake stats or generic filler copy.
- Do not expose designer controls as product UI.

## Token Contract

```css
@import "./system/tokens.registered.css";

body {
  background: var(--ds-bg);
  color: var(--ds-fg);
  font-family: var(--ds-font-body);
}
```

Core tokens:

- `--ds-bg`
- `--ds-fg`
- `--ds-accent`
- `--ds-surface`
- `--ds-muted`
- `--ds-border`
- `--ds-font-display`
- `--ds-font-body`
- `--ds-font-mono`
- `--ds-radius`
- `--ds-radius-pill`

## Component Recipe

- Shell: white page, cool gray sidebar or panel, 1px blue-tinted border.
- Nav: active item uses white fill, border, and blue text.
- KPI: muted label, mono/tabular value, concise factual note.
- Chart: blue data line, muted comparison line, light border grid.
- Table: blue text, muted headers, border rows, no zebra noise.
- Button: 56px pill for primary, gray surface for secondary.
- Modal/drawer: 8px radius, clear title, concise confirmation language.

## Review Checklist

Before finishing:

- Colors are either registered or documented as an approved expansion.
- Typography stacks match `DESIGN.md`.
- Standard radii and CTA radii are correct.
- Accent use is minimal.
- Copy is specific to the artifact.
- Mobile and desktop layouts remain usable.
- Focus states and hover states are visible.
