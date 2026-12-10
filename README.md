# Ritterin Shark und die drei Drachenrätsel

A small top-down browser adventure (German) for a second grader.

**Shark** is a young noble knight (Level 1 fighter, lawful good): long brown hair, chain mail,
a longsword, the round blue shield with the gold shark crest, and her family's signet ring.
Her portrait is on the title screen (embedded in `index.html`, near the end of the script).
Before this game she opened the three gates of the *Freundliche Burg* (Kindly Keep) and the
three bridges of the *Flussdorf* (River Village); Mama, Papa, the villagers, the shopkeepers
and Funki the dragon all mention those adventures.

The world:

1. **Litschgraben** – Shark's home: log cabin with a barn, pool and vegetable garden,
   where Mama, Papa and her newborn sister Valeria Isabella see her off on her adventure.
2. **Gföhl** – the town, on two screens: the river village with the number-spell gate,
   and the market square (Marktplatz) with the Schmiede, Krämerladen and Zuckerlgeschäft.
   Shark earns **Taler** (8 coins hidden around the world, +4 for opening the gate, +2 per
   dragon riddle, at most 18) and spends them in the shops. Before paying she works out the
   change ("13 − 6 = ?") with ten-frame coins and a ten-bridge hint if she gets it wrong.
   Bought things show on her (blue knight's cape, hair ribbon, purple shield, gingerbread heart,
   lantern glow in the forest) and in the wallet bar. Items and prices live in `SHOPS`.
3. **Waldviertel** – forest screens with Austrian wildlife (Hirsch, Reh, Rehkitz,
   Feldhase, Wildschwein, Igel, Eichhörnchen, Uhu, Feuersalamander) and Flocke the fox.
   Two routes lead to the Drachenberg: north through the Tiefer Wald, or west through the
   Birkenhain and up the Felsensteig. East of the Tiefer Wald lies the gloomy **Finsterwald**
   with a chained iron gate that cannot be opened yet (a hook for a future adventure).
4. **Die Drachenhöhle** – befriend Funki the dragon by solving three riddles.
5. **Der große Fluss** – west of the Birkenhain. Shark crosses on stepping stones: three sums,
   each with three stones to choose from. A wrong stone sinks, and she starts again at the bank
   with three new sums. Crossing back works the same way.
6. **The farms** – old **Franz** keeps cows and needs them counted (part-whole); young **Heidi**
   grows vegetables and shares carrots equally between baskets. They give cheese and carrots
   rather than Taler, so the shop sums stay under 20. On Franz's farm, Minka the cat chases
   Pip the mouse and never catches him (`CHASE_ROUTE`).

The math practises ten-bridging, place value, part-whole thinking and equal sharing with
numbers under 20.

## Play

Open `index.html` in any modern browser. No install or internet connection needed.

- Arrow keys: walk
- Space / Enter: talk, continue
- At the river: Space at the water's edge to start, ↑ ↓ to choose a stone, Space to hop
- In puzzles: type the number, Enter to check, Backspace to fix, Esc to leave

## Save slots

After the title screen there are three save slots. A new game asks for a name (at most 9
characters) and a picture from the game's own art; the hero is still called Shark. Each slot
shows the name, area, coins found and how much of the game is done. To delete a game, press →
to reach the bin, then confirm.

The game saves itself when Shark enters an area, finds a coin, opens the gate, solves a riddle,
crosses the river, helps a farmer or buys something. Loading puts her back where she came into that area. To switch games,
reload the page.

The percentage counts every coin, area and riddle (the gate's sum, the dragon's three, the river
and the two farms) as one point each. New coins and areas in `SCENES` count automatically; for a
new one-off task, add its id to `QUESTS`.

Saves live in the browser's `localStorage`, so they stay on that computer and in that browser,
and clearing the browser's site data deletes them.

## Tweak

The `CONFIG` block at the top of `index.html` sets the hero's name, tunic and hair colour,
walking speed, and whether sound is on. The maps live in `SCENES`.

Riddles get new numbers every time they are asked, never the same twice in a row, so answers
cannot be learned by heart (see `fresh`). While a riddle is open its numbers stay, so the hint
still fits. Each new game the dragon picks three of four riddle kinds (place value, part-whole,
subtraction across ten, addition across ten) in random order. Add stories or kinds in
`RIDDLE_KINDS`, and river sums in `RIVER_SUMS`.
