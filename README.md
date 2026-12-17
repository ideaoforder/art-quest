# Art Quest

A pencil-sketch 2D platformer. Everything is one file: `index.html`.

## Play

Open `index.html` in a browser, or use the GitHub Pages site.

- **Keyboard:** ← → move, Space jump, X weapon, C customize (title), P pause, Esc map/title, M mute
- **Controller:** A jump, B/X/Y weapon, Start pause, Select map. On the map: D-pad picks a page, up/down (or shoulders) changes kingdom
- **Touch:** on-screen buttons; tap a page on the map, tap again to play

## Kingdoms

Each kingdom has 8 levels and a boss. Beating the boss opens the next kingdom.

| # | Kingdom | New stuff | Boss |
|---|---|---|---|
| 1 | Doodle Kingdom | erasers, pits, spikes, springs | Scissors |
| 2 | Snowpaper Kingdom | slippery white-out, paper airplanes | White Out |
| 3 | Staple City | hopping paper clips | Stapler |
| 4 | Polka Dot Caves | long gaps with stepping platforms | Hole Punch |
| 5 | Coffee Mountains | coffee drips from above | Giant Mug of Coffee |

Pencils and stomps beat a boss. Paint and glitter color it in until it becomes your friend.

Progress and stars save in the browser. Shift+U on the map unlocks everything.

## Beta World and the Beta Lab

Beat the Giant Mug of Coffee to open **Beta World**: six experiment levels for new platforms
(moving up and down, moving side to side, falling after a second, rips in the page that come and go,
and scribble blocks that erase when you stand on them).

The **Beta Lab** button on the map (L key, or Y on a controller) toggles experiments for the whole game:

- **3 lives**: lose them all and you restart that kingdom (saved progress stays)
- **Limited ink**: weapons run out; ink bottles and checkpoints refill
- **Star gates**: each kingdom needs half the stars of the one before
- **Achievements**: badges for no deaths, every friend, every star
- **New platforms everywhere**: Beta World platforms show up in the five kingdoms

## Customizer

Shape (humanoid, stick figure, dog), color, face, name, and weapon (pencil, paint brush, glitter).

## How levels are made

Kingdom 1 levels 1–3 are hand-made (`ORIG`). The rest come from `genLevel(k, i)`, which strings together
hand-designed chunks (`flat`, `pit`, `stairs`, `climb`, `spring`, `slick`, `bigpit`, `drip`, …) using a seeded
random number generator, so each level is always the same. Kingdom settings (names, which chunks appear,
paper color, background doodles, boss) live in `KINGDOMS`. Change the seed formula or chunk weights there
to reshuffle levels.

Bosses are in `updateBoss()` (behavior) and `BOSSART` (drawing).
