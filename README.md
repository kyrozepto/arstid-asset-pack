# Arstid Asset Pack

![Arstid asset pack](docs/banner.png)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
&nbsp;**Free for anything: personal, commercial, game jams. No credit required.**

A free starter kit of 2D sprites, tiles, effects and icons from **[Arstid](https://arstid.dev/)**,
an indie RPG in development. We pulled the most reusable pieces out of the game so that anyone
building a top-down 3/4-view RPG can start with a living world instead of an empty canvas:
**9 heroes, 29 townsfolk, 22 monsters, 164 environment pieces, tiles, effects and 230 icons.**

Every image is a transparent PNG. Every sprite comes with a small `.json` that tells you its grid,
its anchor point and its animations, so it drops into Godot, Unity, Phaser or your own engine.

> The art was pre-rendered from 3D models at one fixed camera angle, so it fits best in a game
> that looks at the world from the same angle (see [Camera and scale](#camera-and-scale)).

**Get it:** download the zip from [Releases](../../releases), or *Code → Download ZIP* above.

---

## What's inside

| Folder | What | Count |
| --- | --- | --- |
| `characters/heroes/` | Playable classes (novice, swordsman, knight, lord knight, mage, wizard, high wizard) with their main weapons | 9 |
| `characters/townsfolk/` | Villagers, workers, guards, nobles, children, a merchant and two guild masters | 29 |
| `characters/creatures/` | Animals and a horse cart (hen, cat, dove, sheep, duck, dog, ibis, tortoise, horse) | 10 |
| `monsters/field/` | Regular enemies | 16 |
| `monsters/bosses/` | Boss enemies with extra attack animations | 6 |
| `environment/trees/` | Trees | 9 |
| `environment/plants/` | Bushes, grass, flowers, crops | 34 |
| `environment/rocks/` | Rocks, outcrops, ore veins, stumps, logs | 15 |
| `environment/buildings/` | Houses, walls, gates, towers, bridges, stalls | 40 |
| `environment/props/` | Barrels, crates, carts, benches, lamps, signs, furniture… | 66 |
| `tiles/ground/` | Seamless ground textures (grass, water, stone floor, wood planks) and two transparent overlays (dirt specks, leaf litter) | 6 |
| `tiles/surfaces/` | Seamless cliff and stone wall | 2 |
| `fx/` | Particles (glow, motes, leaves, puffs, ripples), a cloud, a magic circle, status overlays (stone, ice, mire) | 18 |
| `icons/items/` | Item icons, `1x` (native) and `4x` (upscaled) | 168 |
| `icons/skills/` | Skill icons, `1x` (20×20) and `4x` (80×80) | 63 |
| `atlas.json` | One index of every sprite sheet in the pack | |

Environment art is grouped into **sets** by style:

| Set | Look |
| --- | --- |
| `countryside` | Green farmland villages: timber houses, fences, hay, wells |
| `vellmoor` | A walled stone city: town houses, market stalls, benches, lamps |
| `quarrystone` | Upland downs: standing stones, tall grasses, wildflowers |
| `oasis` | Desert salt town: domes, palms, jars, rugs, cacti |
| `underways` | Underground works: gate, pipes, crates, wall lamps |
| `sunken-seams` | Old kiln mines: gate arch, anvil, ore cart |
| `interiors` | Indoor furniture: desks, chests, ovens, shelves |

Browse everything at a glance in [`docs/preview/`](docs/preview):

![Heroes](docs/preview/characters-heroes.png)

![Field monsters](docs/preview/monsters-field.png)

![Trees](docs/preview/environment-trees.png)

---

## How a sprite sheet works

![Sheet layout](docs/sheet-anatomy.png)

Every sheet is a grid of equal cells:

- **Columns are animation frames**, left to right.
- **Rows are facing directions** when there are 8 rows. Each row turns the character by 45°.
  **Row 1 faces the camera, row 5 faces away.** Rows 2–4 turn toward one side and rows 6–7
  toward the other, so you can step through the rows as the character turns.
- A sheet with 1 row is a single static image. A sheet with 2–4 rows (grass, flowers, benches)
  holds **variants**: pick any row.
- The **red dot is the pivot**: the point that should sit on the ground (the feet of a character,
  the base of a tree). Place a sprite by putting its pivot on the world position, and draw the
  sprites from back to front by that position.

### The `.json` next to each PNG

```json
{
  "name": "mortar-mite",
  "image": "mortar-mite.png",
  "cellW": 67,
  "cellH": 59,
  "frames": 19,
  "rows": 8,
  "rowMeaning": "facing directions",
  "pivot": [0.5, 0.61],
  "clips": {
    "idle":   { "from": 0, "count": 4, "fps": 5, "loop": true },
    "move":   { "from": 4, "count": 4, "fps": 9, "loop": true },
    "attack": { "from": 8, "count": 5, "times": [0.19, 0.19, 0.1, 0.09, 0.15], "loop": false },
    "hurt":   { "from": 13, "count": 2, "times": [0.09, 0.13], "loop": false },
    "die":    { "from": 15, "count": 4, "times": [0.1, 0.12, 0.14, 0.2], "loop": false }
  }
}
```

| Field | Meaning |
| --- | --- |
| `cellW`, `cellH` | Size of one cell in pixels. |
| `frames` | Number of columns. |
| `rows` | Number of rows (8 = directions). |
| `pivot` | Anchor point inside a cell, as fractions from the **top-left**: `[0.5, 0.61]` = middle, 61% down. |
| `clips` | Named animations. Play frames `from` … `from + count − 1`, either at a steady `fps` or with one duration per frame in `times` (seconds). `loop: false` means play once and hold the last frame. |
| `cells` | Heroes only: frame lists for attacks and gathering that don't run in one straight line (`strike`, `strike2`, `finisher`, `release`, `work`). |

![Named clips](docs/clips.png)

**Cutting a frame out**: the cell for frame `f` in row `r` starts at
`x = f × cellW`, `y = r × cellH`, and is `cellW × cellH` big.

### Hero animations

Hero sheets have 67 frames: `idle`, `walk`, `cast`, `sit`, `hurt`, `die`, three melee strings,
spell release, and five gathering actions (chop, mine, pick herbs, dig, fish). Exact ranges are
in each hero's `.json`.

### Boss animations

Bosses have 39 frames. On top of the normal monster clips they have four special attacks:
`sweep`, `channel`, `charge` and `fissure`. The golem bosses also have a 7-frame `leap`.

---

## Tiles

![Tiles](docs/tiles.png)

- `tiles/ground/` and `tiles/surfaces/` **wrap seamlessly**: repeat them as far as you like.
- `dirt-detail` and `leaf-litter` are mostly transparent: lay them over grass or earth to roughen it.
- They are textures, not autotiles: blend or mask them for edges between grass, dirt and water.

---

## Camera and scale

All sprites were rendered with the same camera, so they match each other in size and angle:

| | |
| --- | --- |
| View | Orthographic (no perspective), looking down **36.7°** from the horizon, turned **24.9°** |
| Light | Sun from the **upper left**, about 54° up |
| Scale | **30 pixels = 1 world unit** in every sprite, so a house and a hero stand at the right size next to each other |
| Outline | 1-pixel dark outline on every sprite |
| Background | Transparent |

Draw everything at the same zoom (1×, 2×, 3×…) with **nearest-neighbour filtering** (no smoothing)
to keep the pixels crisp.

---

## Using it in an engine

**Any engine:** load the PNG, read `cellW`/`cellH` from the `.json`, slice the grid, then set the
sprite's origin from `pivot`.

**Godot 4:** add a `Sprite2D`, set `Hframes = frames`, `Vframes = rows`, then pick a cell with
`frame = row * frames + column`. Set `offset` so the pivot lands on the node's position:
`offset = Vector2((0.5 - pivot.x) * cellW, (0.5 - pivot.y) * cellH)`. Turn texture filtering to
*Nearest*.

**Unity:** import as *Sprite (2D)*, set *Sprite Mode = Multiple*, *Filter Mode = Point*,
*Compression = None*. In the Sprite Editor choose *Slice → Grid By Cell Size* with `cellW × cellH`
and set *Pivot = Custom* to `(pivot.x, 1 − pivot.y)` (Unity measures from the bottom).

**Phaser / web:** `this.load.spritesheet(key, png, { frameWidth: cellW, frameHeight: cellH })`,
then `sprite.setOrigin(pivot[0], pivot[1])`. Frame index = `row * frames + column`.

---

## License: CC0, do anything

This pack is dedicated to the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) ([LICENSE](LICENSE)).
Use it in free or paid games, edit it, recolour it, ship it. You don't need to ask.

**Credit is not required, but it makes our day.** If you want to, a line like this is perfect:

```
Art: Arstid Asset Pack (https://arstid.dev), CC0
```

And if you make something with it, we'd love to see it: open an issue or tag us.

*The pack covers the art only. The Arstid name and logo are not part of it, so please don't
present your game as Arstid or as made by us.*
