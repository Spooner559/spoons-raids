# spoons-raids

Raid guides for **Damage Networks** (WoW Forever), published with GitHub Pages.

| Guide | Folder |
|---|---|
| Barrow Deeps | `barrow-deeps/index.html` |

Each guide is one self-contained HTML file: no build step, no install. Edit it,
commit, and GitHub Pages updates the site in a minute or two.

## Editing the Barrow Deeps guide

Everything you'd want to change lives in the `<script>` block near the bottom of
`barrow-deeps/index.html`:

- `B0`: one entry per boss (TL;DR, role notes, mechanics, callout, in-depth
  notes, wipe causes, sources). Entries are in the **original** boss order:
  Chillhowl, Tangleclaw, Khalith, Amethrax, Well of Sorrow.
- `ORD`: the kill order shown on the page (`[0,3,1,2,4]` = Chillhowl, Amethrax,
  Tangleclaw, Khalith, Well). Change the order here, not by moving `B0` entries.
- `TM`: the timer strips, in `B0` order. Each row is
  `[name, description, colour, [seconds...]]`.
- `C`: the class cheat sheet. Each class has one job per boss, in `B0` order.
- `CHK`: the "Assign before the pull" checklist. `BR`: the "Bring" table.

Check the page on a phone-width window before you push: nothing should scroll
sideways.

## Adding a guide

1. Make a folder, e.g. `onyxia/`, with an `index.html`.
2. Add a card for it in the top-level `index.html`.
