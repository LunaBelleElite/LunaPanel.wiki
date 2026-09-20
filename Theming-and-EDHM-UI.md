# Theming and EDHM-UI

LunaPanel can match your panel's colors to your actual in-game HUD, or you
can pick your own.

## Where the colors come from

Open the settings gear's color pane and you'll see one line telling you
the current source:

- **Matched from your HUD** — LunaPanel found a usable theme, either
  through EDHM-UI (a popular third-party mod that recolors Elite's HUD) or
  from Elite's own HUD colour data directly.
- **Elite orange** — nothing usable was found, so it's fallen back to
  Elite's own stock colour.
- **Your own choice** — you've picked a colour yourself, and it stays that
  way until you reset it.

## The four things a theme colors

- **Border** — the outline around panel elements.
- **Text** — the main text colour.
- **Lit** — the glow a button gets when it's switched on.
- **Background** — the panel's own background. This one's optional: leave
  it untouched and LunaPanel quietly derives a near-black shade of your
  text colour for you, updating automatically as your text colour does.
  Pick one yourself and it stops following.

Each color role can be set from your own detected HUD colours (when
available) or from a standard palette — Background gets its own separate,
darker palette rather than the bright one the other three use, since a
background needs to stay dark to actually work as one.

## Resetting to automatic

One button, in the same colour pane, clears any manual choice across every
role at once and goes back to matching your HUD (or Elite's stock orange,
if nothing better was found).

## If a colour combination is hard to read

LunaPanel checks the contrast between your chosen colours and tells you if
one is hard to make out against the background — but it's advisory only.
Nothing you pick is ever blocked; you can keep a low-contrast combination
if that's genuinely what you want, you'll just be told about it first.

## What happens next

See [Manual Path Overrides](Manual-Path-Overrides) if LunaPanel isn't
finding your EDHM-UI settings on its own.
