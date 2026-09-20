# Branch Steps

A branch step is the one conditional in LunaPanel's macro grammar — it
checks something, then runs one of two completely different sequences
depending on the answer.

## What it does

A branch checks a condition (the same kind of thing a Require or Wait For
step checks) and runs its **then** sequence if it's true, or its **else**
sequence if it isn't — never both, and never neither. If the condition
can't actually be checked (say, the game isn't running), it takes the
**else** side and notes why, rather than refusing to run at all.

## One level deep

A branch can't contain another branch inside either of its sides. The same
limit LunaPanel puts on button folders, for the same reason: it keeps
"which sequence actually ran" simple to reason about, with no need for a
deeper decision tree nobody's actually asked for yet.

## The worked example: Disembark

The **Disembark** macro is the real reason this feature exists. Getting
out of your ship takes a completely different sequence depending on
whether you're docked at a station or sitting on a planet's surface — and
previously, disembarking only worked docked at all.

Now, one button checks whether you're docked:

- **Docked** → the original sequence: open the panel, navigate to
  disembark, confirm.
- **Not docked, but landed on a surface** → a different sequence: open the
  role panel, navigate over, and confirm — waiting for the game to
  actually report you've stepped out before considering it done.

Same button, right sequence either way.

## Editing a branch's steps

Open the branch step in the builder and you'll see its condition plus two
buttons — "Then (however many steps)…" and "Otherwise (however many
steps)…" — each opening its own list where you add, remove, reorder, and
edit steps exactly the way you would at the top level. The only thing you
can't do from inside one of these lists is add another branch — that's the
one-level limit holding.

## What happens next

See [Building Macros](Building-Macros) for every other step kind a branch
can contain.
