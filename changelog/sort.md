# Mayhoo Sort release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.56 (2026-12-01, c6de843)
- Parking sort: a garage with a "?" car in it can't close until you've brought that car to the front.
- Car Pool: the cars lose the hood arrow; the headlights show which way they face.

## 0.52 (2026-12-01, a0c567b)
- Fixes to the look of Corner Shop.

## 0.51 (2026-12-01, b6d126b)
- Fixes to the look of Corner Shop.

## 0.50 (2026-12-01, 50a675d)
- 🎉 New game: Corner Shop. Stock the shelves: three alike clear, and the goods behind slide forward.

## 0.49 (2026-12-01, 1f48bb5)
- A swipe from the screen edge no longer quits a game by accident: it pauses and asks whether to keep playing.

## 0.48 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.

## 0.47 (2026-11-30, 94b3ae9)
- ✨ Car Pool: cars drive round a one-way road to pickup bays, and people walk up in groups and climb in.
- 🎨 Car Pool: buses, semis, tankers, sports cars and more, and riders of all ages.
- 🔊 Car Pool and Parking sort: horns when a car is blocked or the road jams.
- ✨ Parking sort: the road holds 10 cars, and one tap can fill it.
- Improvements to Tube sort and Picture Snap.

## 0.46 (2026-11-30, afd7588)
- Version bumps so every tip-jar app's Play build drops fragment 1.1.0 (9544d6cd)

## 0.45 (2026-11-30, f5a8241)
- Sort 0.45: Parking road holds 12 cars (6 pairs) and a tap may fill it right up
- Sort 0.44: Car Pool's line steps forward when someone leaves it (people used to jump a place at once)

## 0.43 (2026-11-30, 52dda04)
- Sort 0.43: Car Pool people walk up a footpath in small groups to join the line

## 0.42 (2026-11-30, ae38cdc)
- Sort 0.42: Parking traffic jam (or a tap onto a full road) honks a burst of horns before the loss card

## 0.39 (2026-11-30, dba1538)
- Puzzles 0.83: Ava's layout: tools right under the board, Start over is a broom beside the "?", hold Undo to rewind (Duane)
- Sort 0.39: Car Pool's line is one snaking queue with a lane, arrows toward the front and a NEXT tag

## 0.37 (2026-11-30, 4c52c0d)
- Core ToolBar + IconButton: puzzle tools as icons, not words (Duane); Puzzles 0.82 uses them
- Sort 0.37: Car Pool vehicles of many kinds (bug, sports, luxury, SUV, sedan, hatchback, pickup; bus, semi, tanker) in the game's colors

## 0.36 (2026-11-30, 8d03d54)
- Puzzles 0.81: Lot Escape is now Gridlock (Duane); 'Escape the Lot' is kept for a future one-exit game
- Sort 0.36: a Car Pool car waiting to pull out stays in its space (it was drawn sliding backwards onto its neighbour)

## 0.35 (2026-11-30, 481bc41)
- Sort 0.35: Car Pool tidier and no cars through each other
- Numbers 0.26: the Figures tip links the word "article" to Duane's Nerdle article instead of showing the address. Core: RulesActivity shows [word](https://…) in rules and tips as a tappable word (every app)
- Numbers 0.24: Hootie no longer gives Figures tiles away: before the first guess he suggests an opener, after that an equation that fits every color so far (never the answer); rules say so; the first "Duane's pair" tip links his Nerdle article. Core: RulesActivity makes web addresses in Strategy tips tappable too (every app)
- Learn 0.40: Settings has a For grown-ups button: a birth-year check (18+) opens Settings again with Mayhoo Hub, the other apps and the tip page (core SettingsActivity, Mayhoo.familyApp only; affects Learn only)
- Settings: "Your games" is just the record (core, every game app)
- Learn 0.39: no birth-year question; instead Learn's Settings has no way out of the app (core Mayhoo.familyApp hides the Hub link, other games, sponsor/tip and update links; affects Learn only). Practice reminder: fires while the phone is idle (setAndAllowWhileIdle), Settings says when the next one comes or why it won't (notifications off, already practiced today), with a Notification settings button
- Catalog: Arcade's blurb lists Owl Patrol first

## 0.34 (2026-11-30, 854fbbb)
- Small fixes and polish.

## 0.33 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Version bumps for core's back arrow on Settings, Rules and the tip page (4210d0d), per-game tables (c2b6286) and Learn's rules order (abd7002, 4b5f8f0): Hub 0.79, Puzzles 0.78, Duel 0.34, Learn 0.38, Numbers 0.23, Tiles 0.26, Sort 0.33, Arcade 0.6, Board 0.6
- Core RulesActivity: fix openLearning's comment (no longer strategy first)

## 0.32 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page

## 0.31 (2026-11-30, e90485f)
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes

## 0.30 (2026-11-30, 75e801b)
- Solitaire 0.49, Dice 0.28, Numbers 0.21, Sort 0.30: version bumps to ship core's stacked tip buttons (9619804) on Play
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Sort ShotsTest: a mid-game and a win picture for every game (3 tube modes, Parking, Car Pool, Blaster drop and belt, Picture Snap)
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions
- Hub: check GitHub for updates every few hours, not every time it opens
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps

## 0.29 (2026-11-30, 2de8da9)
- Small fixes and polish.

## 0.28 (2026-11-30, ad1bb1e)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared
- Sort 0.28: car horns through core Sfx (26437a0); DropTest brought up to date
- Docs: Kids guide called out on its own, with "no way out without a grown-up" (no Mayhoo owl to the Hub) first; Board tips follow the Arimaa rename
- Learn 0.35 (Families): the menu owl no longer opens Mayhoo Hub (which shows Casino and the tip page), and the Settings gear (every link out: Hub, sponsor) opens only after a grown-ups check, a neutral birth-year question (core Ui.FamilyApp)
- DropTest: replay the found solution for real, check the old 120 deals too, and bound careless play both ways
- DropTest: check every level the game deals can be finished, instead of requiring a simple greedy player to win 80%

## 0.27 (2026-11-30)
- Sort 0.27: end-of-level buttons float over the bottom of the board, so the board no longer shrinks on a win
- Sort 0.26: a color with its own P garage only closes there

## 0.26 (2026-11-30)
- Sort 0.26: a color with its own P garage only closes there
- Hub 0.74: Mayhoo Arcade in the catalog (Crowd Run, Crowd Clash, Owl Patrol)
- Arcade 0.1: the invader game becomes Owl Patrol (owls defend the garden from bugs)
- Arcade 0.1: Star Swarm, the invader shooter
- Sort 0.25: Car Pool on the menu

## 0.25 (2026-11-30)
- Sort 0.25: Car Pool on the menu
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height

## 0.24 (2026-11-30)
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place

## 0.23 (2026-11-30)
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash
- Sort 0.22: horns wait until their sounds have loaded instead of being skipped in the first seconds

## 0.22 (2026-11-30)
- Sort 0.22: horns wait until their sounds have loaded instead of being skipped in the first seconds
- Sort 0.22: Parking cars honk (CC0 horn recording) when the road is nearly full, twice when it's full

## 0.21 (2026-11-29)
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)

## 0.20 (2026-11-29)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder

## 0.19 (2026-11-29)
- Sort 0.19: Parking road cars keep their size but lose the white outline (they looked white)
- Sort 0.18: 12 more Picture Snap photos (New Year's, Easter eggs, Fourth of July, Holi, Thanksgiving, Halloween, Diwali, birthday cake, candy canes, a box of puzzle pieces, cut flowers, musical instruments): 155 pictures

## 0.18 (2026-11-29)
- Sort 0.18: 12 more Picture Snap photos (New Year's, Easter eggs, Fourth of July, Holi, Thanksgiving, Halloween, Diwali, birthday cake, candy canes, a box of puzzle pieces, cut flowers, musical instruments): 155 pictures

## 0.17 (2026-11-29)
- Sort 0.17: Picture Snap folders Holidays and Seasons (winter, autumn, spring, summer) replace Christmas & winter, dogs are in Animals, Tokyo at night added (143); Parking garages across a road are staggered so cars don't bounce back and forth
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: the 'road is full' note only shows when the road really ran out of room

## 0.16 (2026-11-29)
- Sort 0.16: the 'road is full' note only shows when the road really ran out of room
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)
- Sort 0.15: Parking road a clearer shade lighter

## 0.15 (2026-11-29)
- Sort 0.15: Parking road a clearer shade lighter
- Sort 0.15: Parking cars on the road are bigger, outlined in white with a shadow, on a lighter road
- Sort 0.15: Blaster drop: drag a blaster onto the dock place you want (it shoots the bottom pixels nearest its place first; a tap still takes the first free place); no moves counter in either Blaster mode
- Splash: soft dark band and outline behind the app name and version, so they read over light art (Tiles, Numbers)

## 0.14 (2026-11-29)
- Splash: soft dark band and outline behind the app name and version, so they read over light art (Tiles, Numbers)
- Sort 0.13: Parking layouts always fit (gaps counted when scaling), a strip at the top keeps garages off the header, and the traffic light sits there instead of on the road
- Duel 0.26: Double Take has 120 pictures (63 new Gemini ones); each game picks its 57, taking the ones last game didn't use first, so back-to-back games share none
- Sort 0.13: each Parking road layout has its own Gemini town around the edges (main street, park, seaside), clear of the garages
- Sort 0.13: Parking cars drive at an even speed (their place is a share of the real road length), three road layouts (two lanes, ring road, snake) that change by level and flip every other round, garages with striped awnings and bay lines, a Gemini toy-town background; the solver prefers short answers

## 0.12 (2026-11-29)
- Sort 0.12: Blaster drop is harder: bigger blasters that come further out of order (more of them wait and fill the dock), more decoys in later levels (careless play now loses about half the time; every level still checked finishable); the dock-full note clears when a place opens
- Sort 0.12: Blaster belt gets the machine at its bottom-left corner where blasters get on and off, and runs faster (5.5 s lap); Blaster drop fires in real time so several blasters share the dock, blasters with more shots than their color shows wait (and fill the dock), ? blasters, and a full dock of blasters with nothing to shoot loses
- Sort 0.11: the eight new dog pictures redone with varied poses (running, napping, leaping, tug of war, by the lake, snow, garden, chasing a ball)

## 0.11 (2026-11-29)
- Sort 0.11: the eight new dog pictures redone with varied poses (running, napping, leaping, tug of war, by the lake, snow, garden, chasing a ball)
- Sort 0.10: Spartan Stadium picture removed (Duane); eight more pictures of his two maltipoos and an Our dogs folder (142 pictures)

## 0.10 (2026-11-29)
- Sort 0.10: Spartan Stadium picture removed (Duane); eight more pictures of his two maltipoos and an Our dogs folder (142 pictures)
- Sort 0.9: Spartan Stadium is now the outside view after Duane's own photo (big sign board as a plain green panel, no logo)

## 0.9 (2026-11-29)
- Sort 0.9: Spartan Stadium is now the outside view after Duane's own photo (big sign board as a plain green panel, no logo)
- Sort 0.8: Spartan Stadium redone from a real game-day photo (the outside view is gone); two more pictures of Duane's maltipoos without costumes (135 pictures)

## 0.8 (2026-11-29)
- Sort 0.8: Spartan Stadium redone from a real game-day photo (the outside view is gone); two more pictures of Duane's maltipoos without costumes (135 pictures)
- Sort 0.8: a tap always starts the road (and the belt) moving; before, a tap that changed nothing else on screen left the cars waiting
- Sort 0.8: Beaumont Tower (flat pinnacled top) and the outside of Spartan Stadium redone from Wikimedia Commons photos as guides; the maltipoo picture is now Duane's two dogs (gray and white) in an autumn park
- Sort 0.8: Parking fixes from Duane: cars park from the back so the front ones must move first, a full garage of one color closes its gate (cars stay; close every garage to win), one open garage (only the reserved one from level 10), a 2.2-second lap
- Learn 0.22: geography. Maps: find countries by region (Europe, Africa, Asia, North and South America, Oceania) or US states on the map, and capitals (US states; countries of 20M+) with the same spaced repetition as Math Facts; Pin Drop: a Gemini picture and a clue for one of 28 landmarks, drop a pin on the world map, see miles/km and points (1,000, halved every 1,000 km). Map outlines from Natural Earth (public domain, tools/geo/make_geo.py; Crimea drawn with Ukraine, as the US and UN recognize it). Pinch and drag to zoom; wide maps start filling the height; labels stay on screen. Gemini tiles for Maps and Pin Drop.
- Sort 0.7: the outside of Spartan Stadium with its big sign (no logos); Hiroshima Castle redone dark-walled (134 pictures)

## 0.7 (2026-11-29)
- Sort 0.7: the outside of Spartan Stadium with its big sign (no logos); Hiroshima Castle redone dark-walled (134 pictures)
- Sort 0.7: Picture Snap has 133 pictures (43 new from Duane's list: Mackinac Bridge, Arch Rock, Chapel Rock, Kitch-iti-kipi, Beaumont Tower, up-north fall color, Trunk Bay, Hawaii, Isla Mujeres, Costa Rica, Arizona, Seattle, San Francisco, Kyoto, Fuji, Tokyo, Hiroshima, Osaka, Kenroku-en, Korea, Taj Mahal, Venice, Tower Bridge, Great Wall, Hong Kong, Singapore, New York, a maltipoo, Aruba glass beach and colorful ones); the picture list has All and Categories (a list of folders with counts), new Japan and Around the world folders
- Sort 0.6: a full road (Parking) or full holding spots (Blaster belt) shows an Out of room card with Undo and Try again

## 0.6 (2026-11-29)
- Sort 0.6: a full road (Parking) or full holding spots (Blaster belt) shows an Out of room card with Undo and Try again
- Sort 0.6: Parking road runs in real time: cars with nowhere to park keep circling, 8 cars fit on the road, a tap sends as many pairs as fit, and a tap with the road full loses; a jam of cars that can never park also loses
- Sort 0.6: Blaster sort gets a Drop mode (Duane's screenshots): no belt, the picture falls as its bottom row is shot, 5 dock places, decoys that block the blasters behind them, every level checked solvable; Belt/Drop drop-down under the Blaster tile. Parking: slower road trips, plain gray ? cars, the light moved onto the side road, a note when an empty garage is tapped
- Sort 0.6: Parking sort redone from Duane's screenshots: garages of car pairs in three rows along a looping road; tap a garage and its front pairs drive to the first garage they pass with their color in front or empty; a full garage of one color drives off through the tunnel; ? pairs, a reserved P garage, an 8-car road light; new Gemini front-view cars and tunnel
- Sort 0.5: Picture Snap folder chips wrap onto rows of three (no hidden scrolling); shorter folder names

## 0.5 (2026-11-29)
- Sort 0.5: Picture Snap folder chips wrap onto rows of three (no hidden scrolling); shorter folder names
- Sort 0.5: Picture Snap folders: chips for All, Michigan, Christmas & winter, Beach & water, Animals, Treats, Places, Nature and Colorful
- Sort 0.5: Blaster sort runs on a real conveyor belt: up to 5 blasters ride at once at an 8-second lap, 5 holding spots, hidden ? blasters in the columns, decoy blasters in colors the picture doesn't use (from level 5); new Gemini blaster creatures, belt and background
- Duel 0.24: Double Take, a grown-up spot-the-match duel. Two round cards, 8 pictures each (55-card deck, 57 Gemini pictures, any two cards share exactly one); each player taps the match on the card nearest them, wrong tap = 1.5 s lockout; first to 10 or the whole deck, or vs Hootie Easy/Medium/Hard
- Sort 0.4: every Blaster column starts with a blaster that can shoot; Picture Snap adds Pictured Rocks, Miners Castle, Tahquamenon Falls, Spartan Stadium and the Detroit skyline (90 pictures)

## 0.4 (2026-11-29)
- Sort 0.4: every Blaster column starts with a blaster that can shoot; Picture Snap adds Pictured Rocks, Miners Castle, Tahquamenon Falls, Spartan Stadium and the Detroit skyline (90 pictures)
- Sort 0.4: Blaster sort blasters ride a belt round the picture and shoot straight in at their color; leftovers park in 5 holding spots (tap to send again; full spots = stuck). Picture Snap has 85 pictures (63 new Gemini photos incl. Christmas, snow, beaches, a restaurant wall, marina, Lake Michigan, Mackinac Island and bridge, Sleeping Bear, South Manitou lighthouse)
- Play Hub lists Numbers, Tiles, Sort, Learn and Kids (they're on Google Play now)
- Play Hub shows Update as soon as Play has a newer game: play_daily.sh publishes play-versions.json, the Hub reads it (falls back to the versions it was built with)

## 0.3 (2026-11-29)
- Splash: the app name shrinks to fit narrow screens (Mayhoo Numbers, Solitaire, Puzzles ran off the edges)

## 0.2 (2026-11-29)
- Sort 0.2: bigger parking cars that drive round at a watchable speed; Picture Snap never starts with pieces already joined; Enter in Level # plays the level
- Sort 0.2: Parking sort is now a loop road (tap a lane, the front car drives round and parks with its color or in the first empty area; four of a color drive off), new Gemini cars, lawn and trees; Picture Snap pieces that belong together join and move as one; Tube sort modes and Snap sizes in a drop-down under the tile
- Tiles 0.8: the drop-down's ▾ always shows (long labels shorten instead); shorter Mahjong and Hootlands labels
- Tiles 0.5: Hootlands, a terrain-domino habitat builder for 2-4 players
- Numbers 0.7: Cross Sums is now Kakuro and More or Less is now Futoshiki (Duane's pick; no live US trademarks found), saves and best times kept

## 0.1 (2026-11-29)
- Numbers 0.2: Notes is now Pencil; new Auto pencil button keeps every empty square marked with the numbers still possible there, updates as you play, and stays on (in every game) until turned off
- Tiles 0.4: Gemini art: splash (owl eyes with dominoes and mahjong tiles on walnut) and menu tiles for Tiles, Dominoes, All Fives, Block Dominoes and Mahjong Solitaire
- Sort 0.1: balls, blasters and picture pixels draw at full strength (were see-through); a moving ball rises over the tubes then drops in; waiting blasters no longer overlap; Peek button; clearer Level # and Settings wording
- Numbers 0.1: new app (sky blue #0A7FBF) with Sudoku (4x4, 6x6, 9x9 Easy/Medium/Hard), Killer Sudoku, Cross Sums, Calcudoku, More or Less and Figures (5-10 tiles, plus today's equation); notes, undo, Hootie hints, puzzle numbers, best times; Gemini tiles, splash and icon
- Numbers engine: one solver and generator for Sudoku, Killer Sudoku, Cross Sums, Calcudoku and More or Less (every puzzle has exactly one answer, seeded by puzzle number), Hootie's step-by-step hints, and Figures, the guess-the-equation game
- Sort 0.1: parking lots stand above and below a crossing lane (bigger cars on a tall phone); room for Hootie's button under each board; no faint game name behind the boards
- Tiles 0.3: Mahjong layers shade darker as they go down, with an edge on every tile; Hootie's tip no longer makes the table jump; a hint keeps your selection. Hub lists Mayhoo Tiles
- Mayhoo Sort 0.1: new leaf-lime app with Tube sort (Classic, Super tubes, Mystery), Parking sort (reserved lots, ? cars), Blaster sort (pixel pictures cleared from the outside in) and Picture Snap (photo jigsaw at 3x3, 6x6, 9x9); numbered levels with Level #, Hootie hints from a solver
- Learn 1.0: Hootie's tips pop up by themselves in Math Facts (on by default, double-tap to turn off); Settings shows practice sessions and problems solved (core Mayhoo.recordsText); Balance opens straight into play with a level picker once more levels are open, an intro card per level, divide into groups then take a box and a group separately (no colors; "9 acorns in 3 groups"), next level opens after 3 solves and turns gold after 5 (2 on a return), acorns drawn above the pan rim; Play flavor without the tip jar (Families)
- Settings shows only the looks an app uses: no card backs in Puzzles, Duel, Dice or Learn; no table in Casino (its games bring their own felt) or Learn
- Learn 0.3: Math Facts opens straight to setup; 'a few minutes every day' line under the title; How to play puts tips first and explains spaced repetition near the top (core RulesActivity.openLearning: tips first, no card-table colors)
- Learn 0.2 phone fixes: full-strength backgrounds and pictures (paint alpha), roomier setup, keypad at the bottom, buttons clear of the owl, known + learning bar, new facts mixed by size, bigger boxes, steady status height, math-code card tidied; new Balance tile (Hootie, mystery box, acorns)

