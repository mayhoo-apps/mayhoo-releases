# Mayhoo Tiles release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.30 (2026-12-01, 1f48bb5)
- Small improvements and fixes.

## 0.29 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.

## 0.28 (2026-11-30, afd7588)
- Version bumps so every tip-jar app's Play build drops fragment 1.1.0 (9544d6cd)
- Sort 0.45: Parking road holds 12 cars (6 pairs) and a tap may fill it right up
- Puzzles 0.83: Ava's layout: tools right under the board, Start over is a broom beside the "?", hold Undo to rewind (Duane)
- Hub 0.83: tap the owl to check for updates now
- Core ToolBar + IconButton: puzzle tools as icons, not words (Duane); Puzzles 0.82 uses them
- Puzzles 0.81: Lot Escape is now Gridlock (Duane); 'Escape the Lot' is kept for a future one-exit game
- Numbers 0.26: the Figures tip links the word "article" to Duane's Nerdle article instead of showing the address. Core: RulesActivity shows [word](https://…) in rules and tips as a tappable word (every app)
- Numbers 0.24: Hootie no longer gives Figures tiles away: before the first guess he suggests an opener, after that an equation that fits every color so far (never the answer); rules say so; the first "Duane's pair" tip links his Nerdle article. Core: RulesActivity makes web addresses in Strategy tips tappable too (every app)
- Learn 0.40: Settings has a For grown-ups button: a birth-year check (18+) opens Settings again with Mayhoo Hub, the other apps and the tip page (core SettingsActivity, Mayhoo.familyApp only; affects Learn only)
- Settings: "Your games" is just the record (core, every game app)
- Learn 0.39: no birth-year question; instead Learn's Settings has no way out of the app (core Mayhoo.familyApp hides the Hub link, other games, sponsor/tip and update links; affects Learn only). Practice reminder: fires while the phone is idle (setAndAllowWhileIdle), Settings says when the next one comes or why it won't (notifications off, already practiced today), with a Notification settings button
- Catalog: Arcade's blurb lists Owl Patrol first

## 0.27 (2026-11-30, 854fbbb)
- Small fixes and polish.

## 0.26 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Version bumps for core's back arrow on Settings, Rules and the tip page (4210d0d), per-game tables (c2b6286) and Learn's rules order (abd7002, 4b5f8f0): Hub 0.79, Puzzles 0.78, Duel 0.34, Learn 0.38, Numbers 0.23, Tiles 0.26, Sort 0.33, Arcade 0.6, Board 0.6
- Core RulesActivity: fix openLearning's comment (no longer strategy first)
- Core RulesActivity: Learn's ? pages use the standard order (Quick reminder, Full rules, Strategy tips) and label; openLearning now only leaves off the card-table colors. Affects Learn only

## 0.25 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)

## 0.24 (2026-11-30, cfad5e3)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Tiles 0.24: screenshot sweep shows each game mid-game and at its end; Hootlands keeps the finished habitat in view (New game in the button row, not over the board); a computer player's move worked out for an earlier position is dropped instead of applied (found by the sweep)
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions
- Hub: check GitHub for updates every few hours, not every time it opens
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps
- Screenshot sweep: every app's ShotsTest pictures its menu and every screen off the phone; tools/shots.py makes one contact sheet

## 0.23 (2026-11-30, 0875f1b)
- Tiles 0.23: computer players' moves in Dominoes and Hootlands play at half volume (Sfx.playComputer)
- Sound: computer players' moves at half volume (cardui CardSounds, Sfx.COMPUTER)
- Tests: shared plumbing (catalog vs modules and <queries>, release picking, update order, installer failure path, Settings, look sharing, tip ids) and the Hub grid

## 0.22 (2026-11-30, 2de8da9)
- Small fixes and polish.

## 0.21 (2026-11-30, ad1bb1e)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tiles 0.21: tap to hurry in Dominoes and Hootlands: a tap on the table while the computer players go cuts their waits to a blink until it's your turn again; Tiles now passes every house-rules check (known gaps cleared, docs regenerated)
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared
- Docs: Kids guide called out on its own, with "no way out without a grown-up" (no Mayhoo owl to the Hub) first; Board tips follow the Arimaa rename
- Learn 0.35 (Families): the menu owl no longer opens Mayhoo Hub (which shows Casino and the tip page), and the Settings gear (every link out: Hub, sponsor) opens only after a grown-ups check, a neutral birth-year question (core Ui.FamilyApp)
- DropTest: replay the found solution for real, check the old 120 deals too, and bound careless play both ways
- DropTest: check every level the game deals can be finished, instead of requiring a simple greedy player to win 80%

## 0.20 (2026-11-30)
- Tiles 0.20: the board keeps its size when a game or hand ends: the big end buttons float over the bottom of the board (the Puzzles fix) instead of growing the button bar (Mahjong, Dominoes, Hootlands)
- Sort 0.26: a color with its own P garage only closes there
- Hub 0.74: Mayhoo Arcade in the catalog (Crowd Run, Crowd Clash, Owl Patrol)
- Arcade 0.1: the invader game becomes Owl Patrol (owls defend the garden from bugs)
- Arcade 0.1: Star Swarm, the invader shooter
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Tiles 0.19: the Puzzles look across Tiles
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)

## 0.19 (2026-11-30)
- Tiles 0.19: the Puzzles look across Tiles
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)

## 0.18 (2026-11-30)
- Tiles 0.18: every Tiles game picks up where you left it
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash
- Tiles 0.17: Mahjong: no match glow (too easy, Duane); picking a flower or season just reminds that they match any of their kind and to ask Hootie when stuck

## 0.17 (2026-11-30)
- Tiles 0.17: Mahjong: no match glow (too easy, Duane); picking a flower or season just reminds that they match any of their kind and to ask Hootie when stuck
- Tiles 0.16: Mahjong: picking a tile lights every free tile it can pair with, and flowers/seasons say they match any of their kind (Lia thought a seasons pair was a stuck board)

## 0.16 (2026-11-30)
- Tiles 0.16: Mahjong: picking a tile lights every free tile it can pair with, and flowers/seasons say they match any of their kind (Lia thought a seasons pair was a stuck board)
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)

## 0.15 (2026-11-29)
- Sort 0.15: Blaster drop: drag a blaster onto the dock place you want (it shoots the bottom pixels nearest its place first; a tap still takes the first free place); no moves counter in either Blaster mode
- Splash: soft dark band and outline behind the app name and version, so they read over light art (Tiles, Numbers)
- Duel 0.26: Double Take has 120 pictures (63 new Gemini ones); each game picks its 57, taking the ones last game didn't use first, so back-to-back games share none
- Sort 0.13: Parking cars drive at an even speed (their place is a share of the real road length), three road layouts (two lanes, ring road, snake) that change by level and flip every other round, garages with striped awnings and bay lines, a Gemini toy-town background; the solver prefers short answers
- Sort 0.12: Blaster drop is harder: bigger blasters that come further out of order (more of them wait and fill the dock), more decoys in later levels (careless play now loses about half the time; every level still checked finishable); the dock-full note clears when a place opens
- Sort 0.12: Blaster belt gets the machine at its bottom-left corner where blasters get on and off, and runs faster (5.5 s lap); Blaster drop fires in real time so several blasters share the dock, blasters with more shots than their color shows wait (and fill the dock), ? blasters, and a full dock of blasters with nothing to shoot loses
- Sort 0.8: Parking fixes from Duane: cars park from the back so the front ones must move first, a full garage of one color closes its gate (cars stay; close every garage to win), one open garage (only the reserved one from level 10), a 2.2-second lap
- Learn 0.22: geography. Maps: find countries by region (Europe, Africa, Asia, North and South America, Oceania) or US states on the map, and capitals (US states; countries of 20M+) with the same spaced repetition as Math Facts; Pin Drop: a Gemini picture and a clue for one of 28 landmarks, drop a pin on the world map, see miles/km and points (1,000, halved every 1,000 km). Map outlines from Natural Earth (public domain, tools/geo/make_geo.py; Crimea drawn with Ukraine, as the US and UN recognize it). Pinch and drag to zoom; wide maps start filling the height; labels stay on screen. Gemini tiles for Maps and Pin Drop.
- Sort 0.6: Parking road runs in real time: cars with nowhere to park keep circling, 8 cars fit on the road, a tap sends as many pairs as fit, and a tap with the road full loses; a jam of cars that can never park also loses
- Sort 0.6: Blaster sort gets a Drop mode (Duane's screenshots): no belt, the picture falls as its bottom row is shot, 5 dock places, decoys that block the blasters behind them, every level checked solvable; Belt/Drop drop-down under the Blaster tile. Parking: slower road trips, plain gray ? cars, the light moved onto the side road, a note when an empty garage is tapped
- Sort 0.6: Parking sort redone from Duane's screenshots: garages of car pairs in three rows along a looping road; tap a garage and its front pairs drive to the first garage they pass with their color in front or empty; a full garage of one color drives off through the tunnel; ? pairs, a reserved P garage, an 8-car road light; new Gemini front-view cars and tunnel
- Sort 0.5: Blaster sort runs on a real conveyor belt: up to 5 blasters ride at once at an 8-second lap, 5 holding spots, hidden ? blasters in the columns, decoy blasters in colors the picture doesn't use (from level 5); new Gemini blaster creatures, belt and background

## 0.14 (2026-11-29)
- Tiles 0.14: Mahjong: blocked tiles shaded more strongly; 8 bamboo redrawn as eight upright sticks (the M shapes read as letters)

## 0.13 (2026-11-29)
- Tiles 0.13: Mahjong: Gemini engraved faces for every tile (dots, bamboo, numbers, winds, dragons; counts and characters checked); bright always means you can take it and blocked tiles are clearly shaded, no more darkening by layer
- Sort 0.4: every Blaster column starts with a blaster that can shoot; Picture Snap adds Pictured Rocks, Miners Castle, Tahquamenon Falls, Spartan Stadium and the Detroit skyline (90 pictures)
- Sort 0.4: Blaster sort blasters ride a belt round the picture and shoot straight in at their color; leftovers park in 5 holding spots (tap to send again; full spots = stuck). Picture Snap has 85 pictures (63 new Gemini photos incl. Christmas, snow, beaches, a restaurant wall, marina, Lake Michigan, Mackinac Island and bridge, Sleeping Bear, South Manitou lighthouse)
- Play Hub lists Numbers, Tiles, Sort, Learn and Kids (they're on Google Play now)
- Play Hub shows Update as soon as Play has a newer game: play_daily.sh publishes play-versions.json, the Hub reads it (falls back to the versions it was built with)

## 0.12 (2026-11-29)
- Splash: the app name shrinks to fit narrow screens (Mayhoo Numbers, Solitaire, Puzzles ran off the edges)
- Tiles 0.11: Hootlands: no 'X'S HABITAT' label drawn over the NEXT row (the highlighted panel and status line say whose land it is)

## 0.11 (2026-11-29)
- Tiles 0.11: Hootlands: no 'X'S HABITAT' label drawn over the NEXT row (the highlighted panel and status line say whose land it is)
- Tiles 0.10: Hootlands: flip between your land and rivals' while choosing (button, or swipe across the board), claims still work while you look; each unclaimed domino in NEXT shows the rival it would help most and by how much (+N), for blocking
- Tiles 0.9: Duane's feedback
- Sort 0.2: Parking sort is now a loop road (tap a lane, the front car drives round and parks with its color or in the first empty area; four of a color drive off), new Gemini cars, lawn and trees; Picture Snap pieces that belong together join and move as one; Tube sort modes and Snap sizes in a drop-down under the tile
- Tiles 0.8: the drop-down's ▾ always shows (long labels shorten instead); shorter Mahjong and Hootlands labels

## 0.8 (2026-11-29)
- Tiles 0.8: the drop-down's ▾ always shows (long labels shorten instead); shorter Mahjong and Hootlands labels
- Tiles 0.7: menu follows the house rule: each game's tile plays it, and a drop-down under it in the tile's color picks players or layout (remembered), with How to play as its last row; no extra choice screen
- Tiles 0.6: Hootlands from the 8a check: the board no longer jumps when buttons come and go (all Tiles games); round 1 shows only the claim row with a clear label; rows say they're placed in number order / claim after you place; your-turn prompts say what's next; Cancel after the first tap; 'viewing' only on a rival's panel and no claim glow while viewing; '+1 point'

## 0.6 (2026-11-29)
- Tiles 0.6: Hootlands from the 8a check: the board no longer jumps when buttons come and go (all Tiles games); round 1 shows only the claim row with a clear label; rows say they're placed in number order / claim after you place; your-turn prompts say what's next; Cancel after the first tap; 'viewing' only on a rival's panel and no claim glow while viewing; '+1 point'
- Tiles 0.5: Hootlands, a terrain-domino habitat builder for 2-4 players
- Numbers 0.7: Cross Sums is now Kakuro and More or Less is now Futoshiki (Duane's pick; no live US trademarks found), saves and best times kept
- Numbers 0.2: Notes is now Pencil; new Auto pencil button keeps every empty square marked with the numbers still possible there, updates as you play, and stays on (in every game) until turned off
- Tiles 0.4: Gemini art: splash (owl eyes with dominoes and mahjong tiles on walnut) and menu tiles for Tiles, Dominoes, All Fives, Block Dominoes and Mahjong Solitaire

## 0.4 (2026-11-29)
- Tiles 0.4: Gemini art: splash (owl eyes with dominoes and mahjong tiles on walnut) and menu tiles for Tiles, Dominoes, All Fives, Block Dominoes and Mahjong Solitaire
- Numbers 0.1: new app (sky blue #0A7FBF) with Sudoku (4x4, 6x6, 9x9 Easy/Medium/Hard), Killer Sudoku, Cross Sums, Calcudoku, More or Less and Figures (5-10 tiles, plus today's equation); notes, undo, Hootie hints, puzzle numbers, best times; Gemini tiles, splash and icon
- Numbers engine: one solver and generator for Sudoku, Killer Sudoku, Cross Sums, Calcudoku and More or Less (every puzzle has exactly one answer, seeded by puzzle number), Hootie's step-by-step hints, and Figures, the guess-the-equation game
- Tiles 0.3: Mahjong layers shade darker as they go down, with an edge on every tile; Hootie's tip no longer makes the table jump; a hint keeps your selection. Hub lists Mayhoo Tiles

## 0.3 (2026-11-29)
- Tiles 0.3: Mahjong layers shade darker as they go down, with an edge on every tile; Hootie's tip no longer makes the table jump; a hint keeps your selection. Hub lists Mayhoo Tiles
- Mayhoo Sort 0.1: new leaf-lime app with Tube sort (Classic, Super tubes, Mystery), Parking sort (reserved lots, ? cars), Blaster sort (pixel pictures cleared from the outside in) and Picture Snap (photo jigsaw at 3x3, 6x6, 9x9); numbered levels with Level #, Hootie hints from a solver
- Tiles 0.2: Mahjong Solitaire; dominoes line bigger and centred
- Tiles 0.1: new Mayhoo Tiles app (walnut) with Draw, Block and All Fives dominoes for 2-4 players
- Learn 1.0: Hootie's tips pop up by themselves in Math Facts (on by default, double-tap to turn off); Settings shows practice sessions and problems solved (core Mayhoo.recordsText); Balance opens straight into play with a level picker once more levels are open, an intro card per level, divide into groups then take a box and a group separately (no colors; "9 acorns in 3 groups"), next level opens after 3 solves and turns gold after 5 (2 on a return), acorns drawn above the pan rim; Play flavor without the tip jar (Families)
- Settings shows only the looks an app uses: no card backs in Puzzles, Duel, Dice or Learn; no table in Casino (its games bring their own felt) or Learn
- Learn 0.3: Math Facts opens straight to setup; 'a few minutes every day' line under the title; How to play puts tips first and explains spaced repetition near the top (core RulesActivity.openLearning: tips first, no card-table colors)
- Learn 0.2 phone fixes: full-strength backgrounds and pictures (paint alpha), roomier setup, keypad at the bottom, buttons clear of the owl, known + learning bar, new facts mixed by size, bigger boxes, steady status height, math-code card tidied; new Balance tile (Hootie, mystery box, acorns)
- Hub catalog: new Learn blurb (Math Facts that bring back what you miss; Balance mystery box)
- Tiles for Pinochle, TriPeaks, Baccarat, Sumo Push, Threes, Math Facts and Balance; Learn listed (GitHub builds) with a berry tile to match its icon
- Casino: Baccarat (Player, Banker less 5%, Tie 8 to 1; house drawing rules; recent-results dots)
- Solitaire: TriPeaks (three peaks, one up or down from the waste, streaks; hint finds the longest run)

