# Ritterin Shark und die drei Drachenrätsel

A small top-down browser adventure (German) for a second grader. The world:

1. **Litschgraben** – Shark's home: log cabin with a barn, pool and vegetable garden,
   where Mama and Papa send her off on her adventure.
2. **Gföhl** – the town, on two screens: the river village with the number-spell gate,
   and the market square (Marktplatz) with the Schmiede, Krämerladen and Zuckerlgeschäft.
   Nothing can be bought yet; items and prices are ready in `SHOPS` for a future feature.
3. **Waldviertel** – three forest screens with Austrian wildlife (Hirsch, Reh, Rehkitz,
   Feldhase, Wildschwein, Igel, Eichhörnchen, Uhu, Feuersalamander) and Flocke the fox.
4. **Die Drachenhöhle** – befriend Funki the dragon by solving three riddles. The math practises ten-bridging, place value and part-whole thinking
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
