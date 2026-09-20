# Latching, Holding, and Long-Press

Beyond a plain tap, a button can behave three other ways. This page covers
all three, and how to set each one up from the slot editor.

## Latch — hold a key down until you tap it again

Tap once and the key goes down and stays down. Tap the same button again
and it comes back up. Handy for something like holding secondary fire down
to dispatch limpets during a mining run, where you don't want to hold your
actual finger on the screen the whole time.

A latched button glows fully lit so it's obvious at a glance that it's
active. It lets go by itself in a few situations, so nothing gets left
stuck down by accident:

- You tap it again.
- The device's connection drops — the screen sleeps, you lose wifi, or you
  switch pages.
- Elite Dangerous stops being the focused window.
- The LunaPanel server itself shuts down.
- Two minutes pass, no matter what — a backstop, regardless of any of the
  above.

The one thing nothing can catch is a hard kill — Task Manager, a power
cut. In that one case the key stays down until you press it again in-game
yourself.

A macro can't be latched — latch is about holding one key, and a macro is
a sequence of several.

## Hold — held only while your finger is actually on it

Some controls, like thrust, need Elite to see a key held down continuously
rather than tapped. Hold does exactly that: the key goes down the instant
you touch the button and comes up the instant you lift your finger, with
no timer involved at all.

A slot can be Latch or Hold, never both — turning one on in the slot
editor turns the other off automatically.

## Long-press — a second action on the same button

Give a button a second action that fires when you hold it down rather than
tap it. It's independent of Latch and Hold: changing what a button's
ordinary tap does clears any latch on it (since latch is about *how* that
tap fires), but leaves its long-press action exactly as it was — the two
are separate things assigned to the same physical slot.

## Setting these up

Tap a slot to open its edit sheet. Latch and Hold each have their own
toggle right there (both are disabled, with an explanation, on a macro
slot). Long-press gets its own separate action-assignment flow, the same
way you'd assign the slot's primary action.

## What happens next

See [Layouts, Pages, and Folders](Layouts,-Pages,-and-Folders) for how
slots and pages fit together, or [Building Macros](Building-Macros) if
what you actually want is a sequence rather than one held key.
