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
   where Mama, Daddy and her newborn sister Valeria Isabella see her off on her adventure.
   Once she has left home, Daddy works in the garden and Mama takes Valeria Isabella shopping in
   Gföhl (an NPC with `gone()` is away while it returns true). An overgrown path leads south to
   **Der Wunschbrunnen**, a wishing well that Daddy clears once she has befriended the dragon:
   bonus questions for Taler as often as she likes (easy 1, medium 2, hard 3 Taler), while the
   squirrel, hare, hedgehog, deer and songbirds watch and cheer each right answer.
2. **Gföhl** – the town, on two screens: the river village with the number-spell gate,
   and the market square (Marktplatz) with the Schmiede, Krämerladen and Zuckerlgeschäft, plus
   the **Schneiderei** and **Hutmacherei** for outfits (dresses, capes, a flower wreath, a plumed
   helmet, a new crest, a crown, up to 10 Taler; in each group she wears what she bought last).
   Hänsel and Gretel play by the fountain. The village has a church with **Pfarrer Josef**, who
   blesses her, and the **Fischerei** by the river: a fishing rod for 5 Taler. She fishes from the
   dock at Am Drachenberg (a 5-to-0 countdown; press while the lit-up number shows) and sells
   up to 10 fish per game, 1 Taler each.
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
   with a chained iron gate that cannot be opened yet (a hook for a future adventure). Every time
   she tries it, a little werewolf peeks out and growls. Wild boars charge if she gets too close
   and bump her back a square (harmless).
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
   West of Heidi's farm lies **Die Wegkreuzung**, a crossroads with three more roads:
   - South: **Die Honiglichtung**. **Oso** the bear sits under an old tree with a beehive. The bees
     only give honey to good counters, so Shark solves three honey stories from the 2, 5 and 10
     times tables (counting in steps as the hint). Oso shares a pot of **Honig** with her.
   - North: **Die Tischlerei**. **Tischler Opi** shaves bark off a log and gives her three wood tasks
     under 20 (adding planks, logs left over, sharing nails between boards). Then he tells her that
     Holzfäller Jack's wood delivery is late and sends her north.
   - Further north: **Der Holzfällerwald**. A squirrel and a magpie stole **Jack**'s saw, axe and adze
     (Säge, Axt, Dechsel). Five forest screens surround his (Moosgrund, Farnhang, Hohe Tannen,
     Pilzwinkel, Bachgraben). Each new game hides the three tools in three of them, at random
     spots (`makeToolHide`), and Jack says which way each thief went. Each thief gives its tool back
     for one addition with an answer from 30 to 60 (hint: tens first, then ones). With all three back,
     Jack finishes Opi's wood and gives Shark his old spare axe. In the Pilzwinkel, **Omi** asks a
     subtraction (answer 2 to 10); Shark picks that many mushrooms and gets a courage potion
     (Mutzaubertrank) for later.
   - West: **Die Dämmerlichtung**, a gloomy clearing. A fallen tree blocks the path until Shark chops
     it with Jack's axe. The road behind it leads nowhere yet (a hook for a future adventure).
7. **Die Schwertlichtung** – a sunlit clearing north of the Felsensteig, with a sword stuck in a
   stone. Five multiplications (3 · 3 to 9 · 9) each light a red diamond in the grass. When all
   five glow, the **Sonnenschwert** comes free and Shark carries it from then on. Lit diamonds
   are saved.

**Fairy-tale nods** (branch `feature/extension-of-characters`, see BRAINSTORM section 6):
- **Gföhl** grows to three screens. The river screen gets a **Donau** sign, a mill with a water wheel,
  and Hans Guck-in-die-Luft walking up and down. The **Hauptplatz** has the church, the fountain with
  Hänsel and Gretel, Berta's bakery with Max und Moritz, Struwwelpeter, Zappel-Philipp, Friederich in
  bed (the dog eats his sausages), and a cellar where the Basilisk lives. The **Marktplatz** with all
  the shops and Mama is one screen further south. The tapferes Schneiderlein stands by the
  Schneiderei, with big scissors on its wall. The Schmiede sells a test **Schlüssel** for 10 Taler.
- **Gasthaus zum Goldesel** (east of the Waldviertel): rude innkeepers, a lying goat, and the
  Goldesel, which gives five times-table riddles per game for 1 Taler each.
- A sleeping hunter in the Birkenhain, a spinning wheel and gold straw in Funki's cave, Frau Holle at
  the wishing well, and the **Rennwiese** with the tortoise and the hare between the river and Franz.
- **Holzfällerwald**: Reineke Fuchs is the third thief, so each tool has its own thief. New screens:
  the Bremen musicians, the **Krähenlichtung** and the **Waldsee** with the Donauweibchen. On her first
  visit to the clearing, Shark watches Reineke trick the crow out of its cheese (a quest: find
  Reineke on a random tool screen, solve his sum, and get a Glitzerfeder).
- **Finsterwald**: a zigzag path with Rotkäppchen, and the iron gate one screen further east. The
  Schlüssel opens it (another quest). Behind it, four spooky screens lead north: the billy goats
  at the troll bridge, the fox and the sour grapes, and the Hehemann. Side clearings hold
  Rumpelstilzchen at his fire, the Wurzeltzipp, and the sunny clearing of the three Saligen.

Now and then a golden eagle glides over the land, and smoke curls out of Funki's nose.

The math practises ten-bridging, place value, part-whole thinking and equal sharing with
numbers under 20. Oso's 2, 5 and 10 times tables and the thieves' sums up to 60 are the step up,
and the sword stays the hardest challenge: its hints split a multiplication into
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
crosses the river, helps a farmer, lights a diamond, answers one of Oso's or Opi's tasks, gets a
tool back, chops the fallen tree, catches or sells fish, picks one of Omi's mushrooms, earns Taler
at the wishing well or buys something. Where Jack's tools are hidden is saved too. Loading puts her back where she came into that area. To switch games,
reload the page.

The percentage counts every coin, area and riddle (the gate's sum, the dragon's three, the river,
the two farms, the sword, Oso, Opi, Jack, the fallen tree and Omi) as one point each. New coins and areas in `SCENES` count automatically; for a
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
