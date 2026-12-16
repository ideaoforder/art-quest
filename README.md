# Art Quest

A pencil-sketch 2D platformer starring Bob. Everything is one file: `index.html`.

## Play

Open `index.html` in a browser, or use the GitHub Pages site.

- **Keyboard:** ← → move, Space jump, X weapon, C customize, P pause, Esc menu, M mute
- **Controller:** A jump, B/X/Y weapon, Start pause, Select menu
- **Touch:** on-screen buttons

## Customizer

Shape (humanoid, stick figure, dog), color, face, name, and weapon:

- **Pencil:** throw pencils to pop erasers
- **Paint brush:** paint enemies to turn them into friends; splats stay on the page
- **Glitter:** hold to spray; sticks to everything, and covers enemies until they turn friendly

## Editing levels

Levels live in the `LEVELS` array in `index.html`. Each is plain data: pits, platforms, blocks, stars, enemies, flyers, spikes, springs, checkpoints, start and goal columns (40px tiles, 12 rows, ground at row 10).
