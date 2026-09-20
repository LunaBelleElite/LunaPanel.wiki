# Building Macros

A macro is a named sequence of steps that fires from one button — for
anything a single keystroke can't do on its own. This page covers how to
build one, what each kind of step does, and what ships out of the box.

## Where you build one

The macro builder lives on the PC only — right-click the tray icon and
choose **Build a macro**. It used to be possible on-device, but a tablet's
on-screen keyboard covering the pickers made it unworkable, so authoring
moved to the PC entirely. A phone or tablet can still browse macros and put
one on a button — it just can't create, edit, or delete one.

## Every kind of step

The builder offers every step kind in one flat list — nothing hidden
behind an "advanced" toggle — each with a plain-English line explaining
what it does:

- **Press** — press a named Elite control, with a repeat count.
- **Press a key** — press a literal physical key instead of a named
  control, for a key with nothing bound to it yet, or when you want that
  exact key no matter what.
- **Wait** — pause for a set number of milliseconds.
- **Require** — check something's true right now (like being docked). If
  it isn't, the macro logs a warning and carries on anyway — a macro is
  never refused just because a check didn't pass.
- **Wait for** — poll for something to become true, up to a timeout, and
  stop the macro if it never does.
- **Press until** — keep pressing a control until the game actually
  confirms it worked (a status flag or a specific in-game event), rather
  than pressing once and hoping.
- **Wait for event** — wait for a specific thing to happen in-game, with a
  timeout, and an optional list of events that mean it failed instead.
- **Branch** — check something, then run one of two completely different
  sequences depending on the answer. Its own page: [Branch Steps](Branch-Steps).

## Two ways to build a step

- **Pick a control** from the same list used everywhere else in LunaPanel.
- **Press the physical key** you want. LunaPanel checks it against your
  real Elite bindings on the spot and offers to use the matched control
  instead, use the exact key you pressed, or let you back out and try
  again — never decided for you.

**Which one to pick matters later.** A step built from a *control* follows
you if you rebind that key in Elite afterward. A step built from a *raw
key* always fires that exact key, forever, regardless of what you rebind —
that's the tradeoff for choosing it deliberately.

## Before you save

The builder shows two time estimates: about how long the macro takes if
everything happens right away, and up to how long it could take if every
wait runs all the way out. There's no length limit on a macro — a step
that repeats a hundred times or waits an hour saves without complaint —
but a step whose worst case is genuinely long gets a plain note explaining
what that means for the rest of your panel while it's running.

## Stopping a macro mid-run

Press the same macro's button again while it's running and it stops right
there — no waiting, and nothing gets left stuck down. Press a *different*
macro's button while one is already mid-keystroke and you'll be told to
try again in a second instead — that's the keyboard being genuinely busy
with the first one, not a refusal.

## What ships out of the box

- **Six pip-management macros** — one for each single power category
  (Weapons, Engines, Shields), landing it at four pips, and three
  two-category combinations (Engines + Weapons, Shields + Weapons, Shields
  + Engines) that reset first, then push the named categories to four and
  two pips respectively. The three combination macros are newer and still
  being flown in — if a split ever looks off, that's the first place to
  check.
- **Prepare to Dock** — deploys your landing gear, waits for the game to
  actually confirm you've docked (not just that you asked to), then works
  the station services panel to refuel and settle your hardware, all from
  one button.
- **Disembark** — checks whether you're docked or standing on a planet's
  surface and takes the right steps either way. It's the worked example on
  [Branch Steps](Branch-Steps).
- A handful of others for boarding/launching an SRV and the Nomad ground
  vehicle.

## Tuning macro timing

If a press isn't registering reliably, Settings has a **Macro timing**
pane — how long a key is held down, and the gap between presses. It's one
setting for the whole PC, reachable from the tray icon or from any device,
and every connected device sees a change the moment you make it.

## What happens next

See [Branch Steps](Branch-Steps) for a macro that checks what's actually
going on before deciding what to do, and
[Latching, Holding, and Long-Press](Latching,-Holding,-and-Long-Press) for
the other ways a button can behave besides a plain tap.
