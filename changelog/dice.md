# Mayhoo Dice release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.39 (2026-12-01, 1f48bb5)
- 🔊 A soft foghorn when a computer player wins.

## 0.38 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.
- 🎨 Every game has its own table: walnut for Hootzee, felt for Farkle and Threes, a pub table for Shut the Box, a barn for Pig.
- ✨ Bigger Roll buttons, a back arrow on every game, and confetti when you win.
- ✨ Farkle house rules on the menu: three 1s score 1,000, and 4, 5 or 6 of a kind double.
- Left Right Hoot: you roll your own dice each turn.
- Computer players' dice are quieter than yours.

## 0.37 (2026-11-30, afd7588)
- Version bumps so every tip-jar app's Play build drops fragment 1.1.0 (9544d6cd)

## 0.36 (2026-11-30, 563d162)
- Small fixes and polish.

## 0.34 (2026-11-30, 4c52410)
- Dice 0.34: Farkle three 1s back to 300 (the box rules), with 1,000 as a house rule on the menu
- Puzzles 0.83: Ava's layout: tools right under the board, Start over is a broom beside the "?", hold Undo to rewind (Duane)
- Hub 0.83: tap the owl to check for updates now

## 0.33 (2026-11-30, 4c52c0d)
- Core ToolBar + IconButton: puzzle tools as icons, not words (Duane); Puzzles 0.82 uses them
- Dice 0.33: Hootzee and Threes get their own Gemini tables
- Puzzles 0.81: Lot Escape is now Gridlock (Duane); 'Escape the Lot' is kept for a future one-exit game
- Numbers 0.26: the Figures tip links the word "article" to Duane's Nerdle article instead of showing the address. Core: RulesActivity shows [word](https://…) in rules and tips as a tappable word (every app)

## 0.32 (2026-11-30, f9cb4c4)
- Dice 0.32: Farkle three 1s score 1,000 (Duane's call; most rules say 1,000)
- Learn 0.40: Settings has a For grown-ups button: a birth-year check (18+) opens Settings again with Mayhoo Hub, the other apps and the tip page (core SettingsActivity, Mayhoo.familyApp only; affects Learn only)
- Settings: "Your games" is just the record (core, every game app)
- Learn 0.39: no birth-year question; instead Learn's Settings has no way out of the app (core Mayhoo.familyApp hides the Hub link, other games, sponsor/tip and update links; affects Learn only). Practice reminder: fires while the phone is idle (setAndAllowWhileIdle), Settings says when the next one comes or why it won't (notifications off, already practiced today), with a Notification settings button
- Catalog: Arcade's blurb lists Owl Patrol first

## 0.31 (2026-11-30, 286e0ff)
- Dice 0.31: each game has its own table (style guide, Backgrounds)

## 0.30 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Dice 0.30: big Roll buttons, no Auto-roll in Left Right Hoot
- Core RulesActivity: fix openLearning's comment (no longer strategy first)
- Core RulesActivity: Learn's ? pages use the standard order (Quick reminder, Full rules, Strategy tips) and label; openLearning now only leaves off the card-table colors. Affects Learn only
- Back arrow at the top of Settings, Rules and the tip page
- Looks: each app keeps its own table and card back; "Each game's own table" choice

## 0.29 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes

## 0.28 (2026-11-30, 75e801b)
- Solitaire 0.49, Dice 0.28, Numbers 0.21, Sort 0.30: version bumps to ship core's stacked tip buttons (9619804) on Play
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Dice shots: a mid-game picture (with Hootie's tip) and an end picture for every game
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions
- Hub: check GitHub for updates every few hours, not every time it opens
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps

## 0.27 (2026-11-30, cdbd5e4)
- Dice 0.27: computer players' rolls and moves play at about half volume (core Sfx.COMPUTER)
- Sound: computer players' moves at half volume (cardui CardSounds, Sfx.COMPUTER)
- Tests: shared plumbing (catalog vs modules and <queries>, release picking, update order, installer failure path, Settings, look sharing, tip ids) and the Hub grid
- Tests: Pinochle meld table, bidding, must-beat play and hand scoring

## 0.26 (2026-11-30, 2de8da9)
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)
- Dice 0.26: back arrow, win confetti, a gold end button over the table, dice sounds through core Sfx
- Learn 0.36: house rules: back arrow on every game screen (core BackArrow), confetti on a finished round or solved puzzle (core Confetti), end buttons as the core EndPanel floating over the board (Math Facts, Balance, Maps); drops the fixed learn lines from house_rules_known.txt. Grown-ups check before Settings unchanged
- Rules screen: the "Colors on the table" legend only in Cards and Rummy
- Puzzles 0.74: sounds play through core Sfx (no own SoundPool)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared
- Docs: Kids guide called out on its own, with "no way out without a grown-up" (no Mayhoo owl to the Hub) first; Board tips follow the Arimaa rename
- Learn 0.35 (Families): the menu owl no longer opens Mayhoo Hub (which shows Casino and the tip page), and the Settings gear (every link out: Hub, sponsor) opens only after a grown-ups check, a neutral birth-year question (core Ui.FamilyApp)

## 0.25 (2026-11-30)
- Dice 0.25: games resume where you left off; the menu uses drop-downs under each tile (players, How to play, start a new game) instead of a pop-up
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Dice: every game saves where you were and resumes it
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash
- Threes: the last turn of a round says its real score (it said -1)

## 0.24 (2026-11-30)
- Threes: the last turn of a round says its real score (it said -1)
- Dice: tap to hurry the computer players (Threes, Pig, Farkle, Hootzee, Left Right Hoot)

## 0.23 (2026-11-30)
- Dice: tap to hurry the computer players (Threes, Pig, Farkle, Hootzee, Left Right Hoot)
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)
- Sort 0.15: Blaster drop: drag a blaster onto the dock place you want (it shoots the bottom pixels nearest its place first; a tap still takes the first free place); no moves counter in either Blaster mode

## 0.22 (2026-11-29)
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
- Duel 0.24: Double Take, a grown-up spot-the-match duel. Two round cards, 8 pictures each (55-card deck, 57 Gemini pictures, any two cards share exactly one); each player taps the match on the card nearest them, wrong tap = 1.5 s lockout; first to 10 or the whole deck, or vs Hootie Easy/Medium/Hard

## 0.21 (2026-11-29)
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

## 0.20 (2026-11-29)
- Settings shows only the looks an app uses: no card backs in Puzzles, Duel, Dice or Learn; no table in Casino (its games bring their own felt) or Learn
- Learn 0.3: Math Facts opens straight to setup; 'a few minutes every day' line under the title; How to play puts tips first and explains spaced repetition near the top (core RulesActivity.openLearning: tips first, no card-table colors)

## 0.19 (2026-11-29)
- Threes: Keep 2, roll 3 does both in one tap
- Learn 0.2 phone fixes: full-strength backgrounds and pictures (paint alpha), roomier setup, keypad at the bottom, buttons clear of the owl, known + learning bar, new facts mixed by size, bigger boxes, steady status height, math-code card tidied; new Balance tile (Hootie, mystery box, acorns)
- Hub catalog: new Learn blurb (Math Facts that bring back what you miss; Balance mystery box)

## 0.18 (2026-11-28)
- Tiles for Pinochle, TriPeaks, Baccarat, Sumo Push, Threes, Math Facts and Balance; Learn listed (GitHub builds) with a berry tile to match its icon
- Dice: Threes (low score, 3s are zero, keep at least one each roll; Hootie plays the exact odds)
- Casino: Baccarat (Player, Banker less 5%, Tie 8 to 1; house drawing rules; recent-results dots)
- Solitaire: TriPeaks (three peaks, one up or down from the waste, streaks; hint finds the longest run)
- Cards: Pinochle (partnership, bid by 10s from 200, meld card, must-beat play; Hootie plays each card out 400 ways)
- Farkle and Hootzee: drag a finger across the dice to hold (or let go of) several at once

## 0.17 (2026-11-28)
- Farkle and Hootzee: drag a finger across the dice to hold (or let go of) several at once
- Hootie: just the advice and its reason (no "I played the hand out 400 ways")

## 0.16 (2026-11-28)
- Hub tiles now match the app icons: Rummy red, Solitaire blue, Puzzles purple, Casino green, Duel teal, Dice gold, Kids orange

## 0.15 (2026-11-28)
- Icons: friendly round eyes with blush, no ear tufts (they read as angry); Duel is two players facing each other

## 0.14 (2026-11-28)
- New launcher icons: one cream symbol with the Mayhoo owl eyes per app, made with Gemini to Ava's style guide (art/gemini/icons/ICON_STYLE.md); short launcher labels (Cards, Rummy, Hub...)
- Hand and Foot: Hootie plays each choice two trips around the table ahead (100 ways) and scores the table; +183 pts a round over the old advice (3,000 rounds)
- Mayhoo Kids 0.1: Go Fish, Memory and Card War with twelve animal friends

## 0.13 (2026-11-28)
- The owl is Hootie: "Hootie says", "Ask Hootie", HOOTIE over the advice box (Jena's name)
- Farkle: readable 'Farkle ☹️ / 0 pts' panel; slightly bigger scoring guide

## 0.12 (2026-11-28)
- Farkle: readable 'Farkle ☹️ / 0 pts' panel; slightly bigger scoring guide
- Farkle: scoring guide on the table; test that farkle rates match the odds

## 0.11 (2026-11-28)
- Farkle: scoring guide on the table; test that farkle rates match the odds
- Farkle: set-aside dice grouped by what scored, each with its points and name

## 0.10 (2026-11-28)
- Farkle: set-aside dice grouped by what scored, each with its points and name
- Farkle: no foghorn on a farkle; FARKLE! with 0 under it

## 0.9 (2026-11-28)
- Farkle: no foghorn on a farkle; FARKLE! with 0 under it
- Left Right Hoot: more than 5 acorns shows 3 and +N

## 0.8 (2026-11-28)
- Left Right Hoot: more than 5 acorns shows 3 and +N

## 0.7 (2026-11-28)
- Release all eight apps: Dice listed for Play builds (Hub and every Settings list), tip_50/tip_100; Dice joins the daily Play push
- Left Right Hoot: out of acorns, one more time around, then you leave the table

## 0.6 (2026-11-28)
- Left Right Hoot: out of acorns, one more time around, then you leave the table
- Play: daily closed-testing push script (play_daily.sh, hold list) and track tool; tip jar adds tip_50 and tip_100
- Hand and Foot: sampler for the play-it-out Owl (measuring before wiring it in)
- Spades: the Owl plays each bid and card out a few hundred ways; +23 team points a hand over the old Owl (+13 from play, +10 from bids)
- Hearts and Euchre: the Owl plays each card (and Euchre bid) out a few hundred ways; Hearts takes ~4 fewer points a hand, Euchre +0.19 team points a hand
- Phase Rummy: the Owl plays each turn out 400 ways and says how often you make your phase; +13 per round over the old Owl (phase = 100, minus points left)
- Rummy 500: the Owl plays each whole turn out (meld, then the best discard) and picks the best average; +13 pts/hand over the old Owl
- Gin: the Owl plays each choice out 400 ways and picks the best average; beats the old Owl by 4.4 pts/hand (Oklahoma) and 3.0 (regular) over 2,000 hands
- Left Right Hoot: acorn pot in the middle, bigger Gemini acorns, only the dice you'll roll

## 0.5 (2026-11-28)
- Left Right Hoot: acorn pot in the middle, bigger Gemini acorns, only the dice you'll roll
- Left Right Hoot: Gemini tavern table and treasure nest; dice roll on the roller's side of the nest

## 0.4 (2026-11-28)
- Left Right Hoot: Gemini tavern table and treasure nest; dice roll on the roller's side of the nest

## 0.3 (2026-11-28)
- Farkle: mark the dice that score; button says to pick a scoring die first
- Video Poker back to the original big layout; Hootzee two-part scorecard with box descriptions, die corners clipped; Puzzle # in the size dropdown; Tracks: darker grass, bold dots and X's

## 0.2 (2026-11-28)
- Video Poker back to the original big layout; Hootzee two-part scorecard with box descriptions, die corners clipped; Puzzle # in the size dropdown; Tracks: darker grass, bold dots and X's
- Gin: Owl weighs near-melds less, throws loose high cards early; deadwood label clear of a raised card
- Gin: Owl discards by deadwood and the chance unseen cards help the rest of the hand
- Rummy: add regular Gin Rummy; Gin staging area label, deadwood label over the deadwood row
- Casino: Wise Owl advice in the owl box, like every other game
- Mayhoo Dice 0.1: Hootzee, Farkle, Shut the Box, Pig and Left Right Hoot; Hub lists it (GitHub builds only)

## 0.1 (2026-11-28)
- Mayhoo Dice 0.1: Hootzee, Farkle, Shut the Box, Pig and Left Right Hoot; Hub lists it (GitHub builds only)
- Oklahoma Gin: Owl keeps cards one away from a meld (pairs, suited neighbors)
- Fixes: Phase skip picker, DREW tag in Phase and Gin, Crazy Eights suit picker/draw animation/aces low, Video Poker any bet, Pyramid under-waste card in play
- Duel: add Snakes (two players or vs the Owl); catalog lists the five new games
- Casino: add Video Poker (Jacks or Better); menu: lone last tile same size
- Solitaire: add Pyramid
- Rummy: add Oklahoma Gin
- Cards: add Crazy Eights; tiles for the five new games
- Puzzles: Circuits is now connect-the-pairs (colored terminals, wires can't cross, fill every square)
- Puzzles: Circuits (turn wires so every bulb is in a closed loop from + to -; shorts light nothing; 5x5 to 8x8)
- Phase Rummy: after someone goes out, everyone plays until the dealer's turn (dealer plays last); show your own score
- Phase Rummy: the player who discards a skip chooses who loses a turn; bots skip whoever is closest to winning

