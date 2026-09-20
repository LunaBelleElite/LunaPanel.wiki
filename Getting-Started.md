# Getting Started

LunaPanel turns a phone or tablet into a control panel for Elite Dangerous —
tap a button on the device, the command fires in the game on your PC. This
page walks through the first few minutes of setting it up, start to finish.

## What you need first

- A Windows PC running Elite Dangerous. Windows-only, for now.
- A phone or tablet with a browser, on the same home network as that PC.
  Any size works — the layout adapts.

That's it. Nothing to install on the phone or tablet itself.

## 1. Run LunaPanel on the PC

The first time it ever runs, before the tray icon even appears, LunaPanel
checks whether it can find your Elite Dangerous install on its own — it
looks in the usual Steam and Frontier locations. If it finds it, you won't
see this screen again. If it can't, you get a one-time choice: point it at
the right folder yourself, or tell it you'll deal with that later and move
on. Neither answer blocks you from continuing — a missing install just
means bindings and status can't be read yet, and you can fix it anytime
from the tray's **About** window.

Once that's settled, LunaPanel drops into the system tray next to the
clock and stays there. That icon is home base for everything on the PC
side — pairing devices, building macros, checking for updates, all of it.

## 2. Pair your first device

Right-click the tray icon and choose **Add a device**. A small window pops
up with a six-digit code and an address — something like
`192.168.1.42:5000`. That address is only reachable from your own network,
which is exactly the point: nothing about LunaPanel is exposed to the wider
internet.

Pairing only stays open for two minutes at a time, and only while that
window is up. If you don't get to your phone in time, close the window and
open it again for a fresh code.

## 3. Open it on your phone or tablet

Type that address into the browser on your phone or tablet, and enter the
six-digit code when it asks. That's the whole exchange — no account, no
app store, no download.

The moment the code's accepted, the panel loads with a full starter layout
already on it: the basics for flying, docking, and managing your ship,
grouped by what they're for rather than scattered wherever there was room.
You're not starting from a blank grid.

A couple of things worth doing right away:

- **Tap the page once** to go fullscreen and lose the browser's address
  bar — it reads much more like a real control panel that way.
- **Add it to your home screen** (most mobile browsers offer this from
  their share or menu button) so it opens like an app next time, no typing
  the address again.

## What happens next

The device remembers the pairing — you won't see that code again unless
you deliberately forget the device and re-add it. From here, the two
practical next steps are:

- **[Layouts, Pages & Folders](Layouts,-Pages-%26-Folders)** — if you want
  to understand what's already on the starter panel, and how to rearrange
  it.
- **[Building Macros](Building-Macros)** — if you're ready to make a
  button do something the starter set doesn't already cover.

If something in this process didn't go the way this page describes — the
PC and device not finding each other, the code not being accepted, anything
else — see **[Troubleshooting](Troubleshooting)**, or
[open an issue](https://github.com/LunaBelleElite/LunaPanel/issues) and
say what happened.
