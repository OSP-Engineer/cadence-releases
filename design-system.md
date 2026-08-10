# Design system

## Voice to visual

- Measured: restrained surfaces, no gradients, no inflated counters.
- Native: Windows-adjacent Segoe UI stack and squared instrument-panel details.
- Evidence-first: version, digest, source commit, limits, and status are visually
  equal to the offer copy.

## Type

Display and body: Segoe UI Variable, Segoe UI, system sans-serif. Mono:
Cascadia Mono, Consolas, monospace. The release channel makes no font request.

Scale: 12, 14, 16, 18, 24, 34, 52 pixels. Headline line-height 1.02; body 1.6;
measure 68ch. Display tracking is -0.035em; labels use +0.08em.

## Color

Canonical CSS tokens live in `styles.css`. Key pairs:

- `--ink` #e9edf7 on `--bg` #0b0e14: 16.7:1.
- `--muted` #aeb8cc on `--bg` #0b0e14: 9.3:1.
- `--bg` #0b0e14 on `--accent` #9bd4ff: 12.6:1.
- `--ink` #e9edf7 on `--panel` #121722: 14.6:1.
- focus #f6c667 on background/panel: above 9:1.

The single accent is cool blue. Amber is reserved for the unsigned warning and
focus, not general decoration.

## Spacing, radius, border, motion

Spacing: 4, 8, 12, 16, 24, 32, 48, 72, 96 pixels. Radii: 4, 8, 12 pixels.
Borders: 1px #2b3446. Shadows are omitted. Quick motion 120ms, base 200ms,
ease-out cubic-bezier(0.25, 1, 0.5, 1). Reduced motion makes transitions instant.

## Primitives

Skip link, site header/nav, eyebrow, heading, prose, status strip, button-link,
warning, proof table, ordered steps, code block, footer. Native links remain
links; there are no fake buttons, dialogs, menus, toasts, or form controls.
