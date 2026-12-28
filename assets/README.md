# Profile artwork

| Folder | What it is |
| :-- | :-- |
| `banner/` | The animated banner at the top of the profile, one file for each GitHub theme |
| `tools/` | The tiles under **Tools I use most** |
| `badges/` | Static badges, described in [their own notes](badges/README.md) |

## Where the pictures load from

The root README loads its pictures through [jsDelivr](https://www.jsdelivr.com/github). GitHub's
own file server sometimes refuses picture requests, which leaves a broken image on the profile.

- **Banner, tiles, LinkedIn badge and AI tools strip** are pinned to one commit. After changing a
  picture, commit it first, then put the new commit hash in its address in the root README.
- **Stats cards and snake** follow a branch, because they change every six hours. Their workflows
  tell jsDelivr to fetch the new files, and each stats refresh gives them a new version number.

## Tool tiles

Each tile is one hand-editable SVG: a coloured card, an icon and a text label. To add a
tool, copy a tile, change the label, the two card colours and the inner `<svg>`, then add it
to the root README with a link to a public project that uses the tool. Keep the number of
tiles even in both rows: six fit on a desktop row and two on a phone.

The icons come from [skill-icons](https://github.com/tandpfun/skill-icons), copyright (c) 2022
tandpfun, used under the [MIT License](https://github.com/tandpfun/skill-icons/blob/main/LICENSE).
The logos belong to their owners.

## Banner

The banner redraws the marble run on [jadenrazo.dev](https://jadenrazo.dev/) and repeats every
20 seconds. The marbles follow a physics simulation, with gravity, bounces, friction and rolling,
played back as plain CSS animation. The banner rests for the first four seconds, because GitHub's
own scripts block the page while it loads and any movement would stutter. It stands still for
visitors who ask their system for less motion. The lettering is
[Archivo](https://github.com/Omnibus-Type/Archivo), stored as shapes, so no font is loaded.
