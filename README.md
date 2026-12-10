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
   Shark earns **Taler** (32 coins hidden around the world, +4 for opening the gate, +2 per
   dragon riddle). That makes 42, exactly what everything in the shops costs. Before paying she
   works out what is left ("13 − 6 = ?"), or her change from 10 or 20 Taler once she has more than
   20, with ten-frame coins and a ten-bridge hint if she gets it wrong.
   An item with price `null` is sold out. Bought things show on her (blue knight's cape, hair ribbon, purple shield, gingerbread heart,
   lantern glow in the forest) and in the wallet bar. Items and prices live in `SHOPS`.
3. **Waldviertel** – forest screens with Austrian wildlife (Hirsch, Reh, Rehkitz,
   Feldhase, Wildschwein, Igel, Eichhörnchen, Uhu, Feuersalamander) and Flocke the fox.
   Two routes lead to the Drachenberg: north through the Tiefer Wald, or west through the
   Birkenhain and up the Felsensteig. East of the Tiefer Wald lies the gloomy **Finsterwald**
   with a chained iron gate that cannot be opened yet (a hook for a future adventure).
4. **Die Drachenhöhle** – befriend Funki the dragon by solving three riddles. His treasure
   is only for looking at. Once they are friends, the tunnel behind him opens: two screens of
   the **Diamantentunnel**, with diamonds out of reach in the walls. Its far end is boarded up
   and needs a hammer, which the Schmiede lists as sold out (a hook for a future adventure).
5. **Der große Fluss** – west of the Birkenhain. Shark crosses on stepping stones: three sums,
   each with three stones to choose from. A wrong stone sinks, and she starts again at the bank
   with three new sums. Crossing back works the same way.
6. **The farms** – old **Franz** keeps cows and needs them counted (part-whole); young **Heidi**
   grows vegetables and shares carrots equally between baskets. They give cheese and carrots
   rather than Taler. On Franz's farm, Minka the cat chases
   Pip the mouse and never catches him (`CHASE_ROUTE`).
7. **Die Schwertlichtung** – a sunlit clearing north of the Felsensteig, with a sword stuck in a
   stone. Five multiplications (3 · 3 to 9 · 9) each light a red diamond in the grass. When all
   five glow, the **Sonnenschwert** comes free and Shark carries it from then on. Lit diamonds
   are saved.

Now and then a golden eagle glides over the land, and smoke curls out of Funki's nose.

The math practises ten-bridging, place value, part-whole thinking and equal sharing with
numbers under 20. The sword is the one harder challenge: its hints split a multiplication into
easier ones (7 · 8 = 5 · 8 + 2 · 8).

## Play

Open `index.html` in any modern browser. No install or internet connection needed.

The compass at the top right shows N, O, S and W. North is always up, and the letter for the way
Shark faces lights up. The signposts use the same directions.

Tablet or mouse: tap or click anywhere and Shark finds her way there. Hold and drag to make her
follow. Tap a person, animal, sign, gate, shop or stepping stone to use it. Riddles have a number
pad, and a new game has letter buttons for the name. The red × closes a panel.

Keyboard:

- Arrow keys: walk
- Space / Enter: talk, continue
- At the river: Space at the water's edge to start, ↑ ↓ to choose a stone, Space to hop
- M: music on or off (or tap the note at the top right)
- In puzzles: type the number, Enter to check, Backspace to fix, Esc to leave

## Save slots

After the title screen there are three save slots. A new game asks for a name (at most 9
characters) and a picture from the game's own art; the hero is still called Shark. Each slot
shows the name, area, coins found and how much of the game is done. To delete a game, press →
to reach the bin, then confirm.

The game saves itself when Shark enters an area, finds a coin, opens the gate, solves a riddle,
crosses the river, helps a farmer, lights a diamond or buys something. Loading puts her back where she came into that area. To switch games,
reload the page.

The percentage counts every coin, area and riddle (the gate's sum, the dragon's three, the river,
the two farms and the sword) as one point each. New coins and areas in `SCENES` count automatically; for a
new one-off task, add its id to `QUESTS`.

Saves live in the browser's `localStorage`, so they stay on that computer and in that browser,
and clearing the browser's site data deletes them.

## Music

Trumpets play on the title and save slot screens, and a calm harp tune in the game. Both were
written for this game and are played live by the browser, so there are no sound files. The notes
are in `TUNES`. Browsers allow sound only after the first tap or key press, so the trumpets start
then. Switching the music off leaves the sound effects on, and the browser remembers it.

## How tapping works

While drawing, each screen registers its tap areas with `hit()`, and a tap does what the matching
key would do, so keyboard, touch and mouse share the same logic. Taps on the map go to
`worldTap`, and `walkStep` finds the way.

## Tweak

The `CONFIG` block at the top of `index.html` sets the hero's name, tunic and hair colour,
walking speed, and whether sound is on. The maps live in `SCENES`.

Riddles get new numbers every time they are asked, never the same twice in a row, so answers
cannot be learned by heart (see `fresh`). While a riddle is open its numbers stay, so the hint
still fits. Each new game the dragon picks three of four riddle kinds (place value, part-whole,
subtraction across ten, addition across ten) in random order. Add stories or kinds in
`RIDDLE_KINDS`, and river sums in `RIVER_SUMS`.
