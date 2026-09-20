# Self-Updates

LunaPanel can check for and install its own updates, from a single tray
button.

## Checking for an update

Right-click the tray icon and choose **Check for updates** (the same
button also lives in the Status window). One of three things happens:

- **You're already on the latest version** — a message says so, naming
  what you're running.
- **LunaPanel couldn't check** (no internet, or a hiccup reaching GitHub) —
  told plainly, with nothing changed.
- **A newer version is available** — you're asked, by name and version
  number, whether to update. Say no and nothing happens at all.

## What happens if you say yes

The new version downloads, and the install runs with almost no interface
at all — just Windows' own minimal progress indicator, so you can tell
it's actually working rather than wondering if the tray icon has frozen.
There's no separate confirmation screen and nothing to click through.

Once it's done, LunaPanel closes itself down, replaces its own files, and
starts back up automatically — you don't need to relaunch it yourself.

## How you know it worked

The next time LunaPanel starts after an update, you'll see a one-time
message: *"You're all set — LunaPanel just updated itself to {version} and
is back up and running."* It only shows up that once, right after an
update — never on an ordinary launch, and never on a brand-new first
install.

## What happens next

See [Import, Export, and Recovering Layouts](Import,-Export,-and-Recovering-Layouts)
for how your layouts and macros are treated — nothing about an update
touches them either way.
