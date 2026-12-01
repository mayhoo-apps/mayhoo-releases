# Mayhoo Duel release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.38 (2026-12-01, d846054)
- Small improvements and fixes.

## 0.37 (2026-12-01, 1f48bb5)
- A swipe from the screen edge no longer quits a game by accident: it pauses and asks whether to keep playing.

## 0.36 (2026-11-30, afd7588)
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

## 0.35 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Version bumps for core's back arrow on Settings, Rules and the tip page (4210d0d), per-game tables (c2b6286) and Learn's rules order (abd7002, 4b5f8f0): Hub 0.79, Puzzles 0.78, Duel 0.34, Learn 0.38, Numbers 0.23, Tiles 0.26, Sort 0.33, Arcade 0.6, Board 0.6
- Core RulesActivity: fix openLearning's comment (no longer strategy first)
- Core RulesActivity: Learn's ? pages use the standard order (Quick reminder, Full rules, Strategy tips) and label; openLearning now only leaves off the card-table colors. Affects Learn only
- Back arrow at the top of Settings, Rules and the tip page
- Looks: each app keeps its own table and card back; "Each game's own table" choice

## 0.33 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)

## 0.32 (2026-11-30, cfad5e3)
- Duel 0.32: screenshot sheet gets a mid-game and an end picture for every Duel game (ShotsTest.extraScreens); Darts shows 0 left for the winner (was minus the winning throw)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions
- Hub: check GitHub for updates every few hours, not every time it opens
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps
- Screenshot sweep: every app's ShotsTest pictures its menu and every screen off the phone; tools/shots.py makes one contact sheet

## 0.31 (2026-11-30, cdbd5e4)
- Duel 0.31: every sound plays through core Sfx (PongSounds and the Darts/Archery SoundPools now load into the shared pool); Hootie's moves (table tennis hits, snake eating, Double Take taps) play at Sfx.COMPUTER half volume; Duel passes every house-rules check
- Sound: computer players' moves at half volume (cardui CardSounds, Sfx.COMPUTER)
- Tests: shared plumbing (catalog vs modules and <queries>, release picking, update order, installer failure path, Settings, look sharing, tip ids) and the Hub grid
- Tests: Pinochle meld table, bidding, must-beat play and hand scoring

## 0.30 (2026-11-30, 2de8da9)
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)
- Kids 0.37: back arrow (round crayon ‹ in the title strip, back to the Kids menu, never the Hub), no Menu button on the end panel (Play again only), shared core confetti on a win; Kids now passes every house-rules check (known lines dropped, Kids guide updated)
- Rules screen: the "Colors on the table" legend only in Cards and Rummy
- Puzzles 0.74: sounds play through core Sfx (no own SoundPool)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared
- Docs: Kids guide called out on its own, with "no way out without a grown-up" (no Mayhoo owl to the Hub) first; Board tips follow the Arimaa rename
- Learn 0.35 (Families): the menu owl no longer opens Mayhoo Hub (which shows Casino and the tip page), and the Settings gear (every link out: Hub, sponsor) opens only after a grown-ups check, a neutral birth-year question (core Ui.FamilyApp)
- DropTest: replay the found solution for real, check the old 120 deals too, and bound careless play both ways

## 0.28 (2026-11-30)
- Duel 0.28: Double Take picks each game's 57 pictures at random from all 120 (skipping last game's just flipped between two sets)
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)
- Sort 0.15: Blaster drop: drag a blaster onto the dock place you want (it shoots the bottom pixels nearest its place first; a tap still takes the first free place); no moves counter in either Blaster mode

## 0.27 (2026-11-29)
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
- Duel 0.25: Double Take: Hootie is slower to spot the match (Medium 3.2–5.7 s, was 2.3–4.3; Easy and Hard eased too)

## 0.25 (2026-11-29)
- Duel 0.25: Double Take: Hootie is slower to spot the match (Medium 3.2–5.7 s, was 2.3–4.3; Easy and Hard eased too)

## 0.24 (2026-11-29)
- Duel 0.24: Double Take, a grown-up spot-the-match duel. Two round cards, 8 pictures each (55-card deck, 57 Gemini pictures, any two cards share exactly one); each player taps the match on the card nearest them, wrong tap = 1.5 s lockout; first to 10 or the whole deck, or vs Hootie Easy/Medium/Hard
- Sort 0.4: every Blaster column starts with a blaster that can shoot; Picture Snap adds Pictured Rocks, Miners Castle, Tahquamenon Falls, Spartan Stadium and the Detroit skyline (90 pictures)
- Sort 0.4: Blaster sort blasters ride a belt round the picture and shoot straight in at their color; leftovers park in 5 holding spots (tap to send again; full spots = stuck). Picture Snap has 85 pictures (63 new Gemini photos incl. Christmas, snow, beaches, a restaurant wall, marina, Lake Michigan, Mackinac Island and bridge, Sleeping Bear, South Manitou lighthouse)
- Play Hub lists Numbers, Tiles, Sort, Learn and Kids (they're on Google Play now)
- Play Hub shows Update as soon as Play has a newer game: play_daily.sh publishes play-versions.json, the Hub reads it (falls back to the versions it was built with)

## 0.23 (2026-11-29)
- Splash: the app name shrinks to fit narrow screens (Mayhoo Numbers, Solitaire, Puzzles ran off the edges)
- Sort 0.2: Parking sort is now a loop road (tap a lane, the front car drives round and parks with its color or in the first empty area; four of a color drive off), new Gemini cars, lawn and trees; Picture Snap pieces that belong together join and move as one; Tube sort modes and Snap sizes in a drop-down under the tile
- Tiles 0.5: Hootlands, a terrain-domino habitat builder for 2-4 players
- Numbers 0.7: Cross Sums is now Kakuro and More or Less is now Futoshiki (Duane's pick; no live US trademarks found), saves and best times kept
- Numbers 0.2: Notes is now Pencil; new Auto pencil button keeps every empty square marked with the numbers still possible there, updates as you play, and stays on (in every game) until turned off
- Tiles 0.4: Gemini art: splash (owl eyes with dominoes and mahjong tiles on walnut) and menu tiles for Tiles, Dominoes, All Fives, Block Dominoes and Mahjong Solitaire
- Numbers 0.1: new app (sky blue #0A7FBF) with Sudoku (4x4, 6x6, 9x9 Easy/Medium/Hard), Killer Sudoku, Cross Sums, Calcudoku, More or Less and Figures (5-10 tiles, plus today's equation); notes, undo, Hootie hints, puzzle numbers, best times; Gemini tiles, splash and icon
- Numbers engine: one solver and generator for Sudoku, Killer Sudoku, Cross Sums, Calcudoku and More or Less (every puzzle has exactly one answer, seeded by puzzle number), Hootie's step-by-step hints, and Figures, the guess-the-equation game
- Tiles 0.3: Mahjong layers shade darker as they go down, with an edge on every tile; Hootie's tip no longer makes the table jump; a hint keeps your selection. Hub lists Mayhoo Tiles
- Mayhoo Sort 0.1: new leaf-lime app with Tube sort (Classic, Super tubes, Mystery), Parking sort (reserved lots, ? cars), Blaster sort (pixel pictures cleared from the outside in) and Picture Snap (photo jigsaw at 3x3, 6x6, 9x9); numbered levels with Level #, Hootie hints from a solver
- Learn 1.0: Hootie's tips pop up by themselves in Math Facts (on by default, double-tap to turn off); Settings shows practice sessions and problems solved (core Mayhoo.recordsText); Balance opens straight into play with a level picker once more levels are open, an intro card per level, divide into groups then take a box and a group separately (no colors; "9 acorns in 3 groups"), next level opens after 3 solves and turns gold after 5 (2 on a return), acorns drawn above the pan rim; Play flavor without the tip jar (Families)

## 0.22 (2026-11-29)
- Settings shows only the looks an app uses: no card backs in Puzzles, Duel, Dice or Learn; no table in Casino (its games bring their own felt) or Learn
- Learn 0.3: Math Facts opens straight to setup; 'a few minutes every day' line under the title; How to play puts tips first and explains spaced repetition near the top (core RulesActivity.openLearning: tips first, no card-table colors)
- Sumo Push: Gemini ring and wrestlers (fox in red, bear cub in blue, Hootie as a sumo owl), bigger wrestlers

## 0.21 (2026-11-29)
- Sumo Push: Gemini ring and wrestlers (fox in red, bear cub in blue, Hootie as a sumo owl), bigger wrestlers
- Learn 0.2 phone fixes: full-strength backgrounds and pictures (paint alpha), roomier setup, keypad at the bottom, buttons clear of the owl, known + learning bar, new facts mixed by size, bigger boxes, steady status height, math-code card tidied; new Balance tile (Hootie, mystery box, acorns)
- Hub catalog: new Learn blurb (Math Facts that bring back what you miss; Balance mystery box)

## 0.20 (2026-11-28)
- Tiles for Pinochle, TriPeaks, Baccarat, Sumo Push, Threes, Math Facts and Balance; Learn listed (GitHub builds) with a berry tile to match its icon
- Duel: Sumo Push (drag to shove the other wrestler out of the ring; two players or vs Hootie)
- Casino: Baccarat (Player, Banker less 5%, Tie 8 to 1; house drawing rules; recent-results dots)
- Solitaire: TriPeaks (three peaks, one up or down from the waste, streaks; hint finds the longest run)
- Cards: Pinochle (partnership, bid by 10s from 200, meld card, must-beat play; Hootie plays each card out 400 ways)
- Hootie: just the advice and its reason (no "I played the hand out 400 ways")

## 0.19 (2026-11-28)
- Hub tiles now match the app icons: Rummy red, Solitaire blue, Puzzles purple, Casino green, Duel teal, Dice gold, Kids orange

## 0.18 (2026-11-28)
- Icons: friendly round eyes with blush, no ear tufts (they read as angry); Duel is two players facing each other

## 0.17 (2026-11-28)
- New launcher icons: one cream symbol with the Mayhoo owl eyes per app, made with Gemini to Ava's style guide (art/gemini/icons/ICON_STYLE.md); short launcher labels (Cards, Rummy, Hub...)
- Hand and Foot: Hootie plays each choice two trips around the table ahead (100 ways) and scores the table; +183 pts a round over the old advice (3,000 rounds)
- Mayhoo Kids 0.1: Go Fish, Memory and Card War with twelve animal friends

## 0.16 (2026-11-28)
- The owl is Hootie: "Hootie says", "Ask Hootie", HOOTIE over the advice box (Jena's name)

## 0.15 (2026-11-28)
- Release all eight apps: Dice listed for Play builds (Hub and every Settings list), tip_50/tip_100; Dice joins the daily Play push
- Play: daily closed-testing push script (play_daily.sh, hold list) and track tool; tip jar adds tip_50 and tip_100
- Hand and Foot: sampler for the play-it-out Owl (measuring before wiring it in)
- Spades: the Owl plays each bid and card out a few hundred ways; +23 team points a hand over the old Owl (+13 from play, +10 from bids)
- Hearts and Euchre: the Owl plays each card (and Euchre bid) out a few hundred ways; Hearts takes ~4 fewer points a hand, Euchre +0.19 team points a hand
- Phase Rummy: the Owl plays each turn out 400 ways and says how often you make your phase; +13 per round over the old Owl (phase = 100, minus points left)
- Rummy 500: the Owl plays each whole turn out (meld, then the best discard) and picks the best average; +13 pts/hand over the old Owl
- Gin: the Owl plays each choice out 400 ways and picks the best average; beats the old Owl by 4.4 pts/hand (Oklahoma) and 3.0 (regular) over 2,000 hands
- Gin: Owl weighs near-melds less, throws loose high cards early; deadwood label clear of a raised card
- Gin: Owl discards by deadwood and the chance unseen cards help the rest of the hand
- Rummy: add regular Gin Rummy; Gin staging area label, deadwood label over the deadwood row
- Casino: Wise Owl advice in the owl box, like every other game

## 0.14 (2026-11-28)
- Duel: add Snakes (two players or vs the Owl); catalog lists the five new games
- Casino: add Video Poker (Jacks or Better); menu: lone last tile same size
- Solitaire: add Pyramid
- Rummy: add Oklahoma Gin
- Cards: add Crazy Eights; tiles for the five new games
- Puzzles: Circuits is now connect-the-pairs (colored terminals, wires can't cross, fill every square)
- Puzzles: Circuits (turn wires so every bulb is in a closed loop from + to -; shorts light nothing; 5x5 to 8x8)
- Phase Rummy: after someone goes out, everyone plays until the dealer's turn (dealer plays last); show your own score
- Phase Rummy: the player who discards a skip chooses who loses a turn; bots skip whoever is closest to winning
- Darts and Archery: a tap during the bullseye/T20 close-up closes it instead of throwing

## 0.13 (2026-11-27)
- Darts and Archery: a tap during the bullseye/T20 close-up closes it instead of throwing
- Phase Rummy: phases are minimums (a set of 3 can go down as 4, a run of 4 as 5); deck count beside the deck; laid-down note above the hand

## 0.12 (2026-11-26)
- Play builds: in-app updates (Play's flexible update, then Restart to update); Play Hub badges apps that are behind and opens their Play page
- Duel win screens: result near each player, Play again facing each player, one Menu button that reads both ways

## 0.11 (2026-11-26)
- Duel win screens: result near each player, Play again facing each player, one Menu button that reads both ways
- Duel: two-player win screens put each player's result at their own end, buttons in the middle

## 0.10 (2026-11-26)
- Duel: two-player win screens put each player's result at their own end, buttons in the middle

## 0.9 (2026-11-26)
- Duel: Archery (wind per arrow, 4 rounds of 3, Gemini target and range); Duel now on Google Play; bump all seven
- Darts: a fresh random sway for every dart, so no player gets a steadier pattern

## 0.8 (2026-11-26)
- Darts: a fresh random sway for every dart, so no player gets a steadier pattern
- Duel 0.7: Match for two (scattered tiles, Red bottom / Blue top, pair = go again, 10 or 15 pairs from 40 Gemini pictures); steadier darts aim

## 0.7 (2026-11-26)
- Duel 0.7: Match for two (scattered tiles, Red bottom / Blue top, pair = go again, 10 or 15 pairs from 40 Gemini pictures); steadier darts aim

## 0.6 (2026-11-26)
- One shared game list: games read the Hub's catalog, so new apps show up everywhere
- Duel 0.5: Owl covers the whole table and places its shots; Red/Blue win screen with confetti; darts close-up on bullseye and treble 20

## 0.5 (2026-11-26)
- Duel 0.5: Owl covers the whole table and places its shots; Red/Blue win screen with confetti; darts close-up on bullseye and treble 20
- Duel 0.4: Gemini table tennis table on a wooden sports-hall floor, aligned to the court

## 0.4 (2026-11-26)
- Duel 0.4: Gemini table tennis table on a wooden sports-hall floor, aligned to the court
- Duel 0.3: Gemini dartboard on a brick pub wall; Gemini wooden tic-tac-toe board with glass X and O pieces

## 0.3 (2026-11-26)
- Duel 0.3: Gemini dartboard on a brick pub wall; Gemini wooden tic-tac-toe board with glass X and O pieces
- Duel 0.2: table tennis to 5, Tic-Tac-Toe (two players or vs the Owl), Darts 301 (pass the phone)

## 0.2 (2026-11-26)
- Duel 0.2: table tennis to 5, Tic-Tac-Toe (two players or vs the Owl), Darts 301 (pass the phone)
- Mayhoo Duel 0.1: table tennis for two on one phone, or against the Owl

## 0.1 (2026-11-26)
- Mayhoo Duel 0.1: table tennis for two on one phone, or against the Owl
- Label GitHub builds 'Direct' instead of 'GitHub'; bump all six
- Show GitHub or Google Play next to the version (splash and Settings); bump all six
- Tagline under the name on every app's menu
- Settings: our games as small icon tiles, four to a row, name and status underneath
- Play tips through Play Billing; Settings shows our games as picture tiles
- Menu owl goes back to Mayhoo Hub when it's installed
- Play large-screen and edge-to-edge warnings
- Play builds: Hub's developer heads-up banner and its permissions move to the GitHub flavor; no sponsorship reminders or Settings section on Play until Play Billing
- Tracks: the line comes out of a tunnel at A and runs into one at B; given pieces sit on railway gravel. Hand and Foot: discards keep high cards unless someone could go out soon, with honest reasons
- Hand and Foot: the Wise Owl's discard reason counts the copies you actually hold
- Fonts: Cinzel for scores, table labels, titles and the bank; Lora for the Wise Owl's and partners' words; score rows lined up (Us: / Them:)

