# Mayhoo Learn release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.46 (2026-12-01, b967ad8)
- Improvements to Math Solitaire: stacked problems show their answer, and an answer card can go on top of its own stack.

## 0.45 (2026-12-01, 98329a6)
- 🎉 New game: Math Solitaire. Match problem cards to their answers, with three levels from adding to 10 up to times and divide.

## 0.44 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.

## 0.43 (2026-12-01, 0b49011)
- Balance now tells you the goal at the start of every puzzle.
- Settings shows when your next practice reminder will come.
- ✨ Balance opens with picture cards that show how to play, one tip at a time.

## 0.42 (2026-11-30, 493478a)
- Small improvements and fixes.

## 0.41 (2026-11-30, 2ce14bf)
- Learn 0.41: the practice-reminder status line updates as soon as you come back from Android's notification prompt or settings (it said notifications were off until Settings was reopened)

## 0.40 (2026-11-30, 572303b)
- Small fixes and polish.

## 0.39 (2026-11-30, d621a8e)
- Settings: "Your games" is just the record (core, every game app)
- Learn 0.39: no birth-year question; instead Learn's Settings has no way out of the app (core Mayhoo.familyApp hides the Hub link, other games, sponsor/tip and update links; affects Learn only). Practice reminder: fires while the phone is idle (setAndAllowWhileIdle), Settings says when the next one comes or why it won't (notifications off, already practiced today), with a Notification settings button
- Catalog: Arcade's blurb lists Owl Patrol first

## 0.38 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Version bumps for core's back arrow on Settings, Rules and the tip page (4210d0d), per-game tables (c2b6286) and Learn's rules order (abd7002, 4b5f8f0): Hub 0.79, Puzzles 0.78, Duel 0.34, Learn 0.38, Numbers 0.23, Tiles 0.26, Sort 0.33, Arcade 0.6, Board 0.6
- Core RulesActivity: fix openLearning's comment (no longer strategy first)
- Core RulesActivity: Learn's ? pages use the standard order (Quick reminder, Full rules, Strategy tips) and label; openLearning now only leaves off the card-table colors. Affects Learn only
- Back arrow at the top of Settings, Rules and the tip page
- Looks: each app keeps its own table and card back; "Each game's own table" choice
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)

## 0.37 (2026-11-30, cfad5e3)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Learn 0.37: ShotsTest pictures mid-round and end screens (Math Facts question, miss pop-up, end; Balance tipped and solved; Maps Europe, US capitals, end; Pin Drop reveal and two players); the map no longer crashes if a pin is placed before its first draw; end buttons leave room for Hootie's button
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions
- Hub: check GitHub for updates every few hours, not every time it opens
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps
- Screenshot sweep: every app's ShotsTest pictures its menu and every screen off the phone; tools/shots.py makes one contact sheet
- Sound: computer players' moves at half volume (cardui CardSounds, Sfx.COMPUTER)

## 0.36 (2026-11-30, 2de8da9)
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)
- Learn 0.36: house rules: back arrow on every game screen (core BackArrow), confetti on a finished round or solved puzzle (core Confetti), end buttons as the core EndPanel floating over the board (Math Facts, Balance, Maps); drops the fixed learn lines from house_rules_known.txt. Grown-ups check before Settings unchanged
- Rules screen: the "Colors on the table" legend only in Cards and Rummy
- Puzzles 0.74: sounds play through core Sfx (no own SoundPool)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared
- Docs: Kids guide called out on its own, with "no way out without a grown-up" (no Mayhoo owl to the Hub) first; Board tips follow the Arimaa rename

## 0.35 (2026-11-30, bf33e9d)
- Learn 0.35 (Families): the menu owl no longer opens Mayhoo Hub (which shows Casino and the tip page), and the Settings gear (every link out: Hub, sponsor) opens only after a grown-ups check, a neutral birth-year question (core Ui.FamilyApp)
- DropTest: replay the found solution for real, check the old 120 deals too, and bound careless play both ways
- DropTest: check every level the game deals can be finished, instead of requiring a simple greedy player to win 80%
- Sort 0.26: a color with its own P garage only closes there
- Hub 0.74: Mayhoo Arcade in the catalog (Crowd Run, Crowd Clash, Owl Patrol)
- Arcade 0.1: the invader game becomes Owl Patrol (owls defend the garden from bugs)
- Arcade 0.1: Star Swarm, the invader shooter
- Learn 0.34: Maps menu shows Math Facts-style progress rings (green as places are learned, red dot for a recent miss) on every region, the US map and both capitals cards; fix: Maps' spaced-repetition memory was discarded on load (keys not starting with a math sign were skipped), so map progress now carries over between sessions

## 0.34 (2026-11-30)
- Learn 0.34: Maps menu shows Math Facts-style progress rings (green as places are learned, red dot for a recent miss) on every region, the US map and both capitals cards; fix: Maps' spaced-repetition memory was discarded on load (keys not starting with a math sign were skipped), so map progress now carries over between sessions
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog

## 0.33 (2026-11-30)
- Learn 0.33: Pin Drop zooms in up to 120x (a few miles across the screen) so tens of miles matter; the reveal zooms as close as it needs to
- Learn 0.32: region buttons under the world map, each in its map color

## 0.32 (2026-11-30)
- Learn 0.32: region buttons under the world map, each in its map color
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Learn 0.31: the Maps menu is pictures: a world map with each region in its own color (tap a region), a US map in soft colors (tap for the states), and two picture cards for capitals (US states, Countries). Learn gets Robolectric screen shots (ShotTest -> build/learn-shots/robo_*.png)

## 0.31 (2026-11-30)
- Learn 0.31: the Maps menu is pictures: a world map with each region in its own color (tap a region), a US map in soft colors (tap for the states), and two picture cards for capitals (US states, Countries). Learn gets Robolectric screen shots (ShotTest -> build/learn-shots/robo_*.png)
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder
- Learn 0.30: the whole-world map fits the screen again (its box was measured from -180 to 180, which wrapped around the map's center and pushed the Americas off the left edge)

## 0.30 (2026-11-29)
- Learn 0.30: the whole-world map fits the screen again (its box was measured from -180 to 180, which wrapped around the map's center and pushed the Americas off the left edge)
- Learn 0.29: release the flat world map for Pin Drop (0.28 was taken by the splash update)
- Learn 0.28: Pin Drop and Capitals: Countries use a flat rectangular world map (Miller) instead of the rounded Equal Earth, so every coast is easy to reach; regions keep Equal Earth

## 0.29 (2026-11-29)
- Learn 0.29: release the flat world map for Pin Drop (0.28 was taken by the splash update)
- Learn 0.28: Pin Drop and Capitals: Countries use a flat rectangular world map (Miller) instead of the rounded Equal Earth, so every coast is easy to reach; regions keep Equal Earth
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)
- Sort 0.15: Blaster drop: drag a blaster onto the dock place you want (it shoots the bottom pixels nearest its place first; a tap still takes the first free place); no moves counter in either Blaster mode

## 0.28 (2026-11-29)
- Splash: soft dark band and outline behind the app name and version, so they read over light art (Tiles, Numbers)
- Learn 0.27: Pin Drop keeps the confirm (tap places or moves the pin, Drop confirms) but drops the Try again and hand-off buttons: tap the map for another pin, or Keep it; two players confirm in turn with the first pin hidden

## 0.27 (2026-11-29)
- Learn 0.27: Pin Drop keeps the confirm (tap places or moves the pin, Drop confirms) but drops the Try again and hand-off buttons: tap the map for another pin, or Keep it; two players confirm in turn with the first pin hidden
- Learn 0.26: Pin Drop takes fewer taps: a tap on the map is the pin (no Drop button), tap again to try again or Keep it; two players just tap in turn (the first pin stays hidden, no ready button)
- Duel 0.26: Double Take has 120 pictures (63 new Gemini ones); each game picks its 57, taking the ones last game didn't use first, so back-to-back games share none

## 0.26 (2026-11-29)
- Learn 0.26: Pin Drop takes fewer taps: a tap on the map is the pin (no Drop button), tap again to try again or Keep it; two players just tap in turn (the first pin stays hidden, no ready button)
- Duel 0.26: Double Take has 120 pictures (63 new Gemini ones); each game picks its 57, taking the ones last game didn't use first, so back-to-back games share none
- Sort 0.13: Parking cars drive at an even speed (their place is a share of the real road length), three road layouts (two lanes, ring road, snake) that change by level and flip every other round, garages with striped awnings and bay lines, a Gemini toy-town background; the solver prefers short answers
- Sort 0.12: Blaster drop is harder: bigger blasters that come further out of order (more of them wait and fill the dock), more decoys in later levels (careless play now loses about half the time; every level still checked finishable); the dock-full note clears when a place opens
- Learn 0.25: better maps and more Pin Drop. Equal Earth projection for the world and regions (Greenland its true size), Albers for the US; Natural Earth outlines with lakes cut out (Michigan's two peninsulas); 'Capitals: Countries'. Pin Drop: 98 places (70 new Gemini pictures), tap the picture to see it big, up to 3 pins with the distance and a ring (100/70/50%), a closer zoom with country and city names after the reveal (labels kept apart and off the pins), and a two-player pass-and-play mode

## 0.25 (2026-11-29)
- Sort 0.12: Blaster drop is harder: bigger blasters that come further out of order (more of them wait and fill the dock), more decoys in later levels (careless play now loses about half the time; every level still checked finishable); the dock-full note clears when a place opens
- Learn 0.25: better maps and more Pin Drop. Equal Earth projection for the world and regions (Greenland its true size), Albers for the US; Natural Earth outlines with lakes cut out (Michigan's two peninsulas); 'Capitals: Countries'. Pin Drop: 98 places (70 new Gemini pictures), tap the picture to see it big, up to 3 pins with the distance and a ring (100/70/50%), a closer zoom with country and city names after the reveal (labels kept apart and off the pins), and a two-player pass-and-play mode
- Sort 0.12: Blaster belt gets the machine at its bottom-left corner where blasters get on and off, and runs faster (5.5 s lap); Blaster drop fires in real time so several blasters share the dock, blasters with more shots than their color shows wait (and fill the dock), ? blasters, and a full dock of blasters with nothing to shoot loses
- Sort 0.8: Parking fixes from Duane: cars park from the back so the front ones must move first, a full garage of one color closes its gate (cars stay; close every garage to win), one open garage (only the reserved one from level 10), a 2.2-second lap
- Learn 0.23: US maps show the whole country (no West Coast cut off); Pin Drop opens on the whole world

## 0.23 (2026-11-29)
- Learn 0.23: US maps show the whole country (no West Coast cut off); Pin Drop opens on the whole world
- Learn 0.22: geography. Maps: find countries by region (Europe, Africa, Asia, North and South America, Oceania) or US states on the map, and capitals (US states; countries of 20M+) with the same spaced repetition as Math Facts; Pin Drop: a Gemini picture and a clue for one of 28 landmarks, drop a pin on the world map, see miles/km and points (1,000, halved every 1,000 km). Map outlines from Natural Earth (public domain, tools/geo/make_geo.py; Crimea drawn with Ukraine, as the US and UN recognize it). Pinch and drag to zoom; wide maps start filling the height; labels stay on screen. Gemini tiles for Maps and Pin Drop.

## 0.22 (2026-11-29)
- Learn 0.22: geography. Maps: find countries by region (Europe, Africa, Asia, North and South America, Oceania) or US states on the map, and capitals (US states; countries of 20M+) with the same spaced repetition as Math Facts; Pin Drop: a Gemini picture and a clue for one of 28 landmarks, drop a pin on the world map, see miles/km and points (1,000, halved every 1,000 km). Map outlines from Natural Earth (public domain, tools/geo/make_geo.py; Crimea drawn with Ukraine, as the US and UN recognize it). Pinch and drag to zoom; wide maps start filling the height; labels stay on screen. Gemini tiles for Maps and Pin Drop.
- Sort 0.6: Parking road runs in real time: cars with nowhere to park keep circling, 8 cars fit on the road, a tap sends as many pairs as fit, and a tap with the road full loses; a jam of cars that can never park also loses
- Sort 0.6: Blaster sort gets a Drop mode (Duane's screenshots): no belt, the picture falls as its bottom row is shot, 5 dock places, decoys that block the blasters behind them, every level checked solvable; Belt/Drop drop-down under the Blaster tile. Parking: slower road trips, plain gray ? cars, the light moved onto the side road, a note when an empty garage is tapped
- Sort 0.6: Parking sort redone from Duane's screenshots: garages of car pairs in three rows along a looping road; tap a garage and its front pairs drive to the first garage they pass with their color in front or empty; a full garage of one color drives off through the tunnel; ? pairs, a reserved P garage, an 8-car road light; new Gemini front-view cars and tunnel
- Sort 0.5: Blaster sort runs on a real conveyor belt: up to 5 blasters ride at once at an 8-second lap, 5 holding spots, hidden ? blasters in the columns, decoy blasters in colors the picture doesn't use (from level 5); new Gemini blaster creatures, belt and background
- Duel 0.24: Double Take, a grown-up spot-the-match duel. Two round cards, 8 pictures each (55-card deck, 57 Gemini pictures, any two cards share exactly one); each player taps the match on the card nearest them, wrong tap = 1.5 s lockout; first to 10 or the whole deck, or vs Hootie Easy/Medium/Hard
- Sort 0.4: every Blaster column starts with a blaster that can shoot; Picture Snap adds Pictured Rocks, Miners Castle, Tahquamenon Falls, Spartan Stadium and the Detroit skyline (90 pictures)
- Sort 0.4: Blaster sort blasters ride a belt round the picture and shoot straight in at their color; leftovers park in 5 holding spots (tap to send again; full spots = stuck). Picture Snap has 85 pictures (63 new Gemini photos incl. Christmas, snow, beaches, a restaurant wall, marina, Lake Michigan, Mackinac Island and bridge, Sleeping Bear, South Manitou lighthouse)
- Play Hub lists Numbers, Tiles, Sort, Learn and Kids (they're on Google Play now)
- Play Hub shows Update as soon as Play has a newer game: play_daily.sh publishes play-versions.json, the Hub reads it (falls back to the versions it was built with)

## 0.21 (2026-11-29)
- Splash: the app name shrinks to fit narrow screens (Mayhoo Numbers, Solitaire, Puzzles ran off the edges)
- Sort 0.2: Parking sort is now a loop road (tap a lane, the front car drives round and parks with its color or in the first empty area; four of a color drive off), new Gemini cars, lawn and trees; Picture Snap pieces that belong together join and move as one; Tube sort modes and Snap sizes in a drop-down under the tile
- Tiles 0.5: Hootlands, a terrain-domino habitat builder for 2-4 players
- Numbers 0.7: Cross Sums is now Kakuro and More or Less is now Futoshiki (Duane's pick; no live US trademarks found), saves and best times kept

## 0.20 (2026-11-29)
- Learn 0.20: Balance piles put boxes and acorns side by side (never stacked), pans hang at the same height for every puzzle, and the solved box's acorns pop up into a neat block above it with the count in the pan's tag (no label over the beam)
- Learn 0.19: Hootie strategy tips for every fact (9s/8s via 10, make ten, count on/back, down to ten, count up, doubles and near doubles, x4 double-double, x3/x6/x11/x12 tricks, halves for ÷2); Balance has 6 levels: pictures-only 1-2, then the math code and Levels 3-4 redo them with an x box (Gemini) and the equation, 5-6 go further; a level opens after 10 solves, 3 on a return

## 0.19 (2026-11-29)
- Learn 0.19: Hootie strategy tips for every fact (9s/8s via 10, make ten, count on/back, down to ten, count up, doubles and near doubles, x4 double-double, x3/x6/x11/x12 tricks, halves for ÷2); Balance has 6 levels: pictures-only 1-2, then the math code and Levels 3-4 redo them with an x box (Gemini) and the equation, 5-6 go further; a level opens after 10 solves, 3 on a return
- Numbers 0.2: Notes is now Pencil; new Auto pencil button keeps every empty square marked with the numbers still possible there, updates as you play, and stays on (in every game) until turned off
- Tiles 0.4: Gemini art: splash (owl eyes with dominoes and mahjong tiles on walnut) and menu tiles for Tiles, Dominoes, All Fives, Block Dominoes and Mahjong Solitaire
- Numbers 0.1: new app (sky blue #0A7FBF) with Sudoku (4x4, 6x6, 9x9 Easy/Medium/Hard), Killer Sudoku, Cross Sums, Calcudoku, More or Less and Figures (5-10 tiles, plus today's equation); notes, undo, Hootie hints, puzzle numbers, best times; Gemini tiles, splash and icon
- Numbers engine: one solver and generator for Sudoku, Killer Sudoku, Cross Sums, Calcudoku and More or Less (every puzzle has exactly one answer, seeded by puzzle number), Hootie's step-by-step hints, and Figures, the guess-the-equation game
- Learn 0.18: the miss pop-up's Pause is a small part with just the pause symbol; Got it gets the rest of the button
- Learn 0.17: Balance keeps the equation out of Levels 1 and 2; the math code is introduced after 2 solves in Level 3 (or on entering Level 4); a solved scale reads x = ? until the answer is picked, and the prompt no longer states x

## 0.18 (2026-11-29)
- Learn 0.18: the miss pop-up's Pause is a small part with just the pause symbol; Got it gets the rest of the button
- Learn 0.17: Balance keeps the equation out of Levels 1 and 2; the math code is introduced after 2 solves in Level 3 (or on entering Level 4); a solved scale reads x = ? until the answer is picked, and the prompt no longer states x

## 0.17 (2026-11-29)
- Learn 0.17: Balance keeps the equation out of Levels 1 and 2; the math code is introduced after 2 solves in Level 3 (or on entering Level 4); a solved scale reads x = ? until the answer is picked, and the prompt no longer states x
- Learn 0.16: a miss opens a pop-up: "That's not right" (or "Time's up!") with what you typed, the fact and its answer, Hootie's advice with his picture, and a split Pause | Got it button; the fill runs across Got it and moves on at 15 s, Pause stops it and leaves one big Got it

## 0.16 (2026-11-29)
- Learn 0.16: a miss opens a pop-up: "That's not right" (or "Time's up!") with what you typed, the fact and its answer, Hootie's advice with his picture, and a split Pause | Got it button; the fill runs across Got it and moves on at 15 s, Pause stops it and leaves one big Got it
- Tiles 0.3: Mahjong layers shade darker as they go down, with an edge on every tile; Hootie's tip no longer makes the table jump; a hint keeps your selection. Hub lists Mayhoo Tiles
- Mayhoo Sort 0.1: new leaf-lime app with Tube sort (Classic, Super tubes, Mystery), Parking sort (reserved lots, ? cars), Blaster sort (pixel pictures cleared from the outside in) and Picture Snap (photo jigsaw at 3x3, 6x6, 9x9); numbered levels with Level #, Hootie hints from a solver

## 0.15 (2026-11-29)
- Learn 0.15 (vc15; back to 0.x until production): spaced repetition tuned to research: within 3 s = fluent and moves up, slower keeps its box; forgotten facts (lapses) get shorter waits (-20% each, down to half); a first miss comes back right away, ~3 and ~7 questions later; at most 40% of a round is new facts, mixed with known ones
- Learn 1.4: the first miss of a fact in a round is asked again right after Got it ("Now you try it!") and still comes back later; a second miss only comes back later. A fact's dot fills once no copies of it are left

## 1.4 (2026-11-29)
- Learn 1.4: the first miss of a fact in a round is asked again right after Got it ("Now you try it!") and still comes back later; a second miss only comes back later. A fact's dot fills once no copies of it are left
- Learn 1.3: after a miss, a gold Got it button over the keypad; a lighter fill runs across it and after 15 s it moves on by itself (tap it, or any key, to go on sooner)

## 1.3 (2026-11-29)
- Learn 1.3: after a miss, a gold Got it button over the keypad; a lighter fill runs across it and after 15 s it moves on by itself (tap it, or any key, to go on sooner)
- Learn 1.2: a missed fact pauses (4.5 s, or tap to go on) with the right answer on the card and Hootie's way to remember it (rhymes and patterns for 7×8, 3×4, 6×8, 6×6, 8×8, 4×6; think-addition / think-times with the answer)

## 1.2 (2026-11-29)
- Learn 1.2: a missed fact pauses (4.5 s, or tap to go on) with the right answer on the card and Hootie's way to remember it (rhymes and patterns for 7×8, 3×4, 6×8, 6×6, 8×8, 4×6; think-addition / think-times with the answer)
- Learn 1.1: Gemini splash (owl eyes on berry with math signs, acorns, mystery box, little scale), also for the Play feature graphic

## 1.1 (2026-11-29)
- Learn 1.1: Gemini splash (owl eyes on berry with math signs, acorns, mystery box, little scale), also for the Play feature graphic
- Learn 1.0: Hootie's tips pop up by themselves in Math Facts (on by default, double-tap to turn off); Settings shows practice sessions and problems solved (core Mayhoo.recordsText); Balance opens straight into play with a level picker once more levels are open, an intro card per level, divide into groups then take a box and a group separately (no colors; "9 acorns in 3 groups"), next level opens after 3 solves and turns gold after 5 (2 on a return), acorns drawn above the pan rim; Play flavor without the tip jar (Families)

## 1.0 (2026-11-29)
- Learn 1.0: Hootie's tips pop up by themselves in Math Facts (on by default, double-tap to turn off); Settings shows practice sessions and problems solved (core Mayhoo.recordsText); Balance opens straight into play with a level picker once more levels are open, an intro card per level, divide into groups then take a box and a group separately (no colors; "9 acorns in 3 groups"), next level opens after 3 solves and turns gold after 5 (2 on a return), acorns drawn above the pan rim; Play flavor without the tip jar (Families)
- Settings shows only the looks an app uses: no card backs in Puzzles, Duel, Dice or Learn; no table in Casino (its games bring their own felt) or Learn
- Learn 0.9: 0 for ÷ means 0 ÷ 1…12 (never ÷ 0); optional daily practice reminder in Settings (off by default, asks for notification permission only when turned on, skips days already practiced, says how many facts are due)

## 0.9 (2026-11-29)
- Learn 0.9: 0 for ÷ means 0 ÷ 1…12 (never ÷ 0); optional daily practice reminder in Settings (off by default, asks for notification permission only when turned on, skips days already practiced, says how many facts are due)
- Learn 0.8: Math Facts picker is a list of signs: a circle turns each on, tapping a row opens its numbers 0-12 (0 is new, not for ÷) with All/Clear; closed rows show what's picked ("1–4")

## 0.8 (2026-11-29)
- Learn 0.8: Math Facts picker is a list of signs: a circle turns each on, tapping a row opens its numbers 0-12 (0 is new, not for ÷) with All/Clear; closed rows show what's picked ("1–4")

## 0.7 (2026-11-29)
- Learn 0.7: Math Facts picker scrolls when it doesn't fit, Start stays pinned below it (never covers the sections), tighter sections with 3-4 signs; drag up/down scrolls, a sideways drag from a number swipes numbers on/off, a tap toggles
- Learn 0.6: Math Facts answers count by themselves, right or wrong: half a second after the answer's number of digits is typed (⌫ fixes a slip), or after a 1.5 s pause; 10 s per question (the card's band runs down), then it counts as a miss

## 0.6 (2026-11-29)
- Learn 0.6: Math Facts answers count by themselves, right or wrong: half a second after the answer's number of digits is typed (⌫ fixes a slip), or after a 1.5 s pause; 10 s per question (the card's band runs down), then it counts as a miss
- Learn 0.5: Balance skips the last 8 puzzles of a level; Level 2 has more box/acorn combinations (2-5 boxes, 2-7 acorns each)

## 0.5 (2026-11-29)
- Learn 0.5: Balance skips the last 8 puzzles of a level; Level 2 has more box/acorn combinations (2-5 boxes, 2-7 acorns each)
- Learn 0.4: each sign has its own colored row of numbers (swipe to toggle, All/Clear); a right answer shows green for half a second before it counts; Balance: 3 puzzles per level then Level N+1 is suggested, warm light behind piles, Make N groups shares acorns one group per box and a swiped group leaves with its box

## 0.4 (2026-11-29)
- Learn 0.4: each sign has its own colored row of numbers (swipe to toggle, All/Clear); a right answer shows green for half a second before it counts; Balance: 3 puzzles per level then Level N+1 is suggested, warm light behind piles, Make N groups shares acorns one group per box and a swiped group leaves with its box
- Learn 0.3: Math Facts opens straight to setup; 'a few minutes every day' line under the title; How to play puts tips first and explains spaced repetition near the top (core RulesActivity.openLearning: tips first, no card-table colors)

## 0.3 (2026-11-29)
- Learn 0.3: Math Facts opens straight to setup; 'a few minutes every day' line under the title; How to play puts tips first and explains spaced repetition near the top (core RulesActivity.openLearning: tips first, no card-table colors)

## 0.2 (2026-11-29)
- Learn 0.2 phone fixes: full-strength backgrounds and pictures (paint alpha), roomier setup, keypad at the bottom, buttons clear of the owl, known + learning bar, new facts mixed by size, bigger boxes, steady status height, math-code card tidied; new Balance tile (Hootie, mystery box, acorns)
- Hub catalog: new Learn blurb (Math Facts that bring back what you miss; Balance mystery box)
- Learn 0.2: Math Facts with full control and spaced repetition; Balance rebuilt as a real scale

## 0.1 (2026-11-28)
- Tiles for Pinochle, TriPeaks, Baccarat, Sumo Push, Threes, Math Facts and Balance; Learn listed (GitHub builds) with a berry tile to match its icon
- Mayhoo Learn 0.1: Math Facts (20 against the clock, misses come back, best times and stars) and Balance (algebra on a balance scale, four levels); berry open-book icon
- Casino: Baccarat (Player, Banker less 5%, Tie 8 to 1; house drawing rules; recent-results dots)
- Solitaire: TriPeaks (three peaks, one up or down from the waste, streaks; hint finds the longest run)
- Cards: Pinochle (partnership, bid by 10s from 200, meld card, must-beat play; Hootie plays each card out 400 ways)
- Hootie: just the advice and its reason (no "I played the hand out 400 ways")
- Hub tiles now match the app icons: Rummy red, Solitaire blue, Puzzles purple, Casino green, Duel teal, Dice gold, Kids orange
- Hand and Foot: Hootie plays each choice two trips around the table ahead (100 ways) and scores the table; +183 pts a round over the old advice (3,000 rounds)
- Mayhoo Kids 0.1: Go Fish, Memory and Card War with twelve animal friends
- The owl is Hootie: "Hootie says", "Ask Hootie", HOOTIE over the advice box (Jena's name)
- Release all eight apps: Dice listed for Play builds (Hub and every Settings list), tip_50/tip_100; Dice joins the daily Play push
- Play: daily closed-testing push script (play_daily.sh, hold list) and track tool; tip jar adds tip_50 and tip_100

