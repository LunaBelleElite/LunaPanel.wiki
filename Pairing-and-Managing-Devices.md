# Pairing and Managing Devices

[Getting Started](Getting-Started) covers pairing your first device. This
page covers everything after that: adding more devices, naming them,
telling them apart, editing one from the PC, and forgetting one you no
longer use.

## Adding another device

Pairing is closed by default — nothing can join unless you deliberately
open it, and only for two minutes at a time. There are two ways to open it:

- **From the PC** — right-click the tray icon, choose **Add a device**, and
  a window shows a fresh six-digit code with a countdown underneath it. If
  the countdown runs out before you get to your phone, just close the
  window and open it again for a new code.
- **From a device you've already paired** — open its Settings and choose
  **Add another device**. The new code shows up right there on the screen
  you're already holding, which is the one most people actually use: you're
  holding your phone, you want to add your tablet, and walking over to the
  PC just to read a number off the screen is exactly the kind of friction
  LunaPanel exists to remove.

Either way, type the code into the new device's browser the same way you
did the first time, and it's in.

A couple of things worth knowing: the code only works once — the moment a
device successfully pairs with it, that code is dead, even if time was left
on the clock. And pairing one device never affects any device already
paired — closing the window, letting a code expire, none of that touches
devices that are already in. Once you're paired, you're paired until
someone deliberately removes you.

## Naming a device

When you pair, you're given the chance to name the device — "My Phone,"
"Cockpit Tablet," whatever makes sense to you. Leave it blank and LunaPanel
names it for you based on its screen size ("Phone," then "Phone 2" if you
add a second one, and so on). Names are just a label for your own benefit —
two devices can even share a name without anything breaking, since
LunaPanel tells them apart by a lot more than what you called them.

## Seeing what's paired

Open Settings → Devices, from the PC or from any paired device, and you'll
see every device that's currently paired: its name, whether LunaPanel
thinks it's a phone or a tablet, when it first paired, and when it was last
seen. Nothing here ever shows the actual pairing credential — just enough
to recognize which device is which.

## Editing a device's layout from the PC

Sometimes it's easier to fix a layout with a real keyboard and a big screen
than to poke at it on the device itself. From the PC's Settings → Devices,
choose **Edit this device live** next to any paired phone or tablet, and
you're now editing that device's actual, real arrangement — not a copy. If
that device's own screen happens to be open at the same time, it updates
instantly as you work. A banner across the top reminds you which device
you're editing, with a button to stop and go back to editing your own.

This is different from saving a layout to a file and loading it elsewhere
(covered in [Import, Export, and Recovering Layouts](Import,-Export,-and-Recovering-Layouts)) —
this is for when the device is right there on your network and you just
want to fix it directly.

## Forgetting a device

Lost your phone, or retired an old tablet? Open Settings → Devices — from
the PC, or from any *other* paired device — and forget the one you no
longer want. The moment you do, that device is cut off immediately; it
can't quietly stay connected.

A couple of deliberate choices here: nothing ever expires or forgets a
device automatically — no idle timeout, nothing cleaned up in the
background. If a device stops being paired, it's because someone chose
that. And a device can never forget itself — you always remove a lost
phone from somewhere else, never from the phone that's already gone.

Forgetting a device doesn't throw away the layout it had — see
[Import, Export, and Recovering Layouts](Import,-Export,-and-Recovering-Layouts)
for how to get it back if you pair that same device again later, or hand
its old layout to a different one.

## What happens next

With more than one device paired, you might want each one arranged
differently — see [Layouts, Pages, and Folders](Layouts,-Pages,-and-Folders)
for how buttons, pages, and folders work, and how to copy a layout from one
device to another instead of building it twice.
