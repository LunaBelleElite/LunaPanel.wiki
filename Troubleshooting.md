# Troubleshooting

A few real problems worth knowing the shape of, and what actually caused
each one.

## A button fires but nothing happens in the game

Two different causes look identical from the panel's side — LunaPanel
reports the press as sent either way — so it's worth knowing both:

- **Elite is running as administrator and LunaPanel isn't** (or the other
  way around). Windows quietly blocks a keystroke sent between programs at
  different privilege levels, without telling either program it happened.
  LunaPanel checks for this before every press and will tell you plainly
  when it's the cause — the fix is running both at the same privilege
  level, elevated or not.
- **Elite isn't actually the focused window.** If something else has
  focus — Discord, a browser, anything — your keystroke goes there
  instead, silently. Make sure Elite is the active window before pressing
  a panel button.

## EDHM colors aren't showing up even though LunaPanel says it found them

This was a real bug, fixed: LunaPanel used to say "found" the moment
EDHM-UI's settings file merely existed, even if nothing usable could
actually be read from it. It now only reports found once a real, usable
theme resolves. If you still see a mismatch after updating, it likely
means EDHM-UI's own data folder isn't where LunaPanel expects it — see
[Manual Path Overrides](Manual-Path-Overrides).

## LunaPanel can't find Elite Dangerous

If Steam is installed somewhere other than its default location, older
versions of LunaPanel could miss it entirely — fixed by also checking
Steam's real recorded location in the Windows registry. If it's still not
found, point LunaPanel at it manually (see
[Manual Path Overrides](Manual-Path-Overrides)) — and make sure you're
picking the folder that *contains* the "Products" folder, not "Products"
itself, since that's a real mistake worth double-checking.

## Buttons look garbled or overlap right after a cold launch, on a phone

Seen once, in portrait, on the very first load after a cold start — the
browser reported its own screen size before it had actually settled,
so button text was sized against the wrong dimensions. LunaPanel now waits
for the screen to settle before its first real layout pass, plus a quiet
automatic follow-up shortly after. If you ever see this happen anyway,
rotating the device once and back has always cleared it.

## A held key doesn't come back up after a crash

If LunaPanel is force-closed — Task Manager, a power cut — a key held by
Latch or Hold can stay down in-game, since none of LunaPanel's normal
release conditions get a chance to run. This is a known, accepted limit
rather than a bug: press the physical key or panel button yourself to
release it.

## A two-category pip preset feels off

The three combined pip-preset macros (Engines + Weapons, Shields +
Weapons, Shields + Engines) are newer than the three single-category ones
and still being flown in for real. If a split feels wrong, that's the
first place to look — the single-category presets aren't affected.

## Getting help

[Open an issue](https://github.com/LunaBelleElite/LunaPanel/issues) and
describe what happened. Attach the log file from
`%LocalAppData%\LunaPanel\Logs\` (a new one is written each day; the
tray's About window has a button that opens the folder directly) along
with whatever error text you saw — that's usually what turns "it broke"
into something that can actually be tracked down.
