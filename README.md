# Ritterin Shark und die drei Drachenrätsel

A small top-down browser adventure (German) for a second grader: start at home, where
Mama and Papa send Shark off on her adventure, follow the path north to explore the village,
talk to the villagers, open the number-spell gate, walk through the enchanted forest
(Zauberwald) past Flocke the fox, and befriend Funki the dragon in his cave by
solving three riddles. The math practises ten-bridging, place value and part-whole thinking
with numbers under 20.

## Play

Open `index.html` in any modern browser. No install or internet connection needed.

- Arrow keys: walk
- Space / Enter: talk, continue
- In puzzles: type the number, Enter to check, Backspace to fix, Esc to leave

## Tweak

The `CONFIG` block at the top of `index.html` sets the hero's name, tunic and hair colour,
walking speed, and whether sound is on. The maps live in `SCENES`.

Every time the game is opened, the gate gets a new sum and the dragon picks three of four
riddle kinds (place value, part-whole, subtraction across ten, addition across ten) in random
order, each with new numbers and a random story. Add stories or kinds in `RIDDLE_KINDS`.
