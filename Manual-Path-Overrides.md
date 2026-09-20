# Manual Path Overrides

LunaPanel looks for Elite Dangerous and your EDHM-UI settings on its own.
This page covers what it checks, and how to point it at the right place
yourself if it can't find something.

## What it finds automatically

- **Elite Dangerous**, installed via Steam (including a non-default
  install location), Epic, or the standalone Frontier launcher.
- **EDHM-UI's live theme settings**, if you have it installed.
- **Your bindings and current keybind preset.**
- **The game's live status and journal files**, from their standard
  location.

## When it can't find something

The very first time LunaPanel ever runs, before the tray icon even
appears, it tells you plainly whether it found Elite Dangerous. Found it?
You'll never see this screen again. Didn't? You get a one-time choice:
point it at the right folder yourself, or tell it you'll deal with it
later — either way, this screen only ever shows up once.

## Pointing it at the right place yourself

Open the tray icon's **About** window. It has two manual overrides:

- **Elite Dangerous install** — pick the folder yourself. LunaPanel checks
  what you chose and tells you plainly if it's wrong (like pointing at the
  "Products" folder itself instead of the folder that contains it) rather
  than silently accepting a bad path.
- **EDHM-UI settings** — pick the settings file directly, if LunaPanel
  can't find it on its own.

Picking a folder here fully replaces LunaPanel's own automatic search for
that one thing — it won't try to merge your choice with whatever it might
have found elsewhere.

## After you pick one

LunaPanel offers to restart right away. The new path only takes effect
after that restart — there's no live switch-over while it's running.

## What happens next

See [Theming and EDHM-UI](Theming-and-EDHM-UI) for what LunaPanel actually
does with your EDHM-UI settings once it finds them.
