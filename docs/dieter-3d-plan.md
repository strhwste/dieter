# Dieter 3D — forward plan

A planned depth/elevation variant of the Dieter theme. Upstream added a `dieter-3d`
configuration once (commits `2bc088e`, `fa9a517`) and then removed it; this document is
the plan for bringing it back properly on the 2026 frontend.

## Goal

A third visual language beside `dieter-dark` / `dieter-light` / `dieter-authentic`:
the same Rams palette, but with **tactile depth** — soft elevation, subtle gradients and
defined surfaces instead of the flat "no boxes" look.

## Design principles

- Keep the palette identical (muted green `#517d64`, Rams yellow `#ffd700`, warm neutrals).
- Introduce elevation: cards get a soft drop shadow and a 1px hairline border.
- Surfaces step up in lightness (background < card < dialog < popup).
- Controls (switches, radios, buttons) get a raised "physical" feel: inset track when off,
  filled when on, with a slightly larger thumb.

## Variables to override (on top of the base semantic layer)

| Group | Examples |
| ----- | -------- |
| Elevation | `ha-card-box-shadow`, `ha-card-border-color`, `ha-card-border-width` |
| Surfaces | `ha-color-surface-default/low/lower`, `card-background-color`, `secondary-background-color` |
| Dialogs | `ha-dialog-surface-background`, `ha-dialog-border-radius`, `ha-dialog-box-shadow` |
| Controls | `ha-switch-*`, `ha-radio-option-*`, `ha-icon-button-background` |
| Gradients | applied via `card-mod-card` for card headers / sliders |

## Implementation notes

- Reuse the existing `ha-color-*` semantic layer; `dieter-3d` only re-points surfaces and
  shadows, so it inherits the 2026 Web Awesome compatibility for free.
- Depth is added with `card-mod-card` (shadow + border + gradient) so it works on any card.
- Name the theme `dieter-3d` and set `card-mod-theme: dieter-3d`.

## Testing plan

1. Load each theme and confirm dropdowns / secondary buttons / dialogs keep contrast.
2. Check elevation on dashboard, more-info dialog and settings.
3. Verify light/dark mode independence (dieter-3d is fixed-color like the others).

## Open questions

- Shadow strength: subtle (Rams restraint) vs. pronounced "3D"?
- Should `dieter-3d` replace or sit beside the current flat dark theme?
- Gradient direction (top-lit vs. flat) for the Braun-era look.