# Design System Inspired by Coinbase

Version: `2026-07-10.ai-optimized`

This is the production-ready package for the current registered Open Design system `user:design-system-inspired-by-coinbase`. The system is optimized in place from the existing extraction output rather than duplicated.

## What This Package Is

A clean blue fintech design system for HTML prototypes, dashboards, decks, forms, and product surfaces. The strongest usable identity is:

- white product canvas
- link-blue foreground
- single hover/accent blue
- cool gray grouped surfaces
- muted blue secondary text
- 1px blue-tinted borders
- 8px standard radius
- 56px CTA pill radius
- system-safe Display and CoinbaseText fallback stacks

## File Map

| File | Purpose |
| --- | --- |
| `DESIGN.md` | Canonical design direction, evidence notes, tokens, component rules, and review gate. |
| `BRAND.md` | Brand-facing usage guide for color, type, voice, logo gaps, and product posture. |
| `SKILL.md` | Agent-facing implementation instructions for using this design system. |
| `brand.json` | Structured package payload with provenance, tokens, contrast, components, and caveats. |
| `system/tokens.registered.css` | Strict six-color CSS token file for new production-style artifacts. |
| `system/starter.html` | Focused implementation starter and preview cards using the strict registered palette. |
| `system/variables.css` | Generated full token set from the brand engine; useful as scaffolding, not strict brand core. |
| `system/variables.dark.css` | Generated dark theme variables from the engine. |
| `system/kit.html` | Generated light component kit preview. |
| `system/kit.dark.html` | Generated dark component kit preview. |
| `system/artifacts/*.html` | Generated deliverable examples from the original engine pass. |
| `context/input-DESIGN.md` | Source note used by the extractor. |

## Evidence Status

Measured locally:

- registered palette in `DESIGN.md` and `brand.json`
- generated token graph in `system/seed.json`, `system/theme.json`, `system/tokens.*.json`, and `system/variables*.css`
- component preview patterns in `system/kit.html`, `system/kit.dark.html`, and generated artifacts
- typography stacks and motion tokens in generated variables

Not available in this project:

- reachable live website URL
- Figma file
- GitHub source repository
- logo files
- image or illustration assets
- downloadable font files
- source screenshots

The source note mentions broader Coinbase-like observations, including `#0052ff`, dark sections, and four proprietary font family names. Those are preserved as provenance in `DESIGN.md` but are not active registered tokens.

## Which Token File To Use

Use `system/tokens.registered.css` when you need strict brand consistency. It exposes:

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

Use `system/variables.css` only when you want the generated Ant-style implementation palette. That file contains many derived colors for statuses and presets; they are not the narrow registered brand identity.

## Implementation Guidance

1. Start with white canvas and blue foreground.
2. Use cool gray surfaces for grouped UI.
3. Use blue accent sparingly for hover/focus and isolated emphasis.
4. Keep cards and panels at 8px radius with 1px borders.
5. Use 56px radius for primary pill CTAs.
6. Use muted text for metadata and secondary explanations.
7. Use text labels, border treatments, and icons for status unless a status palette expansion is approved.
8. Use tabular numerals for financial/product dashboards.

## Quality Gate

Before shipping an artifact from this system:

- no unsupported color literals in strict artifacts
- no fake metrics or generic filler copy
- no logo fabrication
- no nested cards
- no decorative gradients or orbs
- mobile layouts remain usable without horizontal scrolling
- interactive controls have focus and hover states
- implementation files link back to the token source they use

## Remaining Gaps

The package is production-usable for HTML prototyping, but the following would improve fidelity if supplied later:

- official logo or wordmark asset
- actual CoinbaseDisplay/CoinbaseSans/CoinbaseText font files or licensed CDN paths
- source screenshots for computed typography and responsive behavior
- real component examples from a live or code source
- explicit approval to expand the strict palette with dark and semantic status colors

## Provenance

Formalized by Open Design from candidate 1154fd03-b860-40c2-b2aa-383150c661b7.
