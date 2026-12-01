# Mayhoo Rummy release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.145 (2026-12-01, fb0de1c)
- Hand and Foot: Hootie and the computer players put down more books first and save closing piles with 2s for later.

## 0.144 (2026-12-01, a32414e)
- Hand and Foot: smarter twos. With a pair in hand, Hootie and the computer players put the 2 on the pair instead of using it to close a pile.

## 0.143 (2026-12-01, fc0b660)
- Hand and Foot: when Hootie saves your 2, it says why.

## 0.142 (2026-12-01, 7559549)
- Hand and Foot: Hootie lays out your whole turn, puts a 2 with your higher pair, and early in a round holds a lone 2 when two pairs could use it.

## 0.141 (2026-12-01, c7f77e9)
- Improvements to Hootie's advice in Hand and Foot.

## 0.140 (2026-12-01, 05a8648)
- Improvements to Hootie's advice in Hand and Foot.

## 0.139 (2026-12-01, 5f56e71)
- Improvements to Hootie's advice in Hand and Foot.

## 0.138 (2026-12-01, c305ce8)
- Improvements to Hootie's advice in Hand and Foot.

## 0.137 (2026-12-01, 1f48bb5)
- 🔊 A soft foghorn when the computer players win.

## 0.136 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.

## 0.135 (2026-11-30, 69c574f)
- 🎨 New tables for Hand and Foot and Phase Rummy.

## 0.134 (2026-11-30, afd7588)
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

## 0.133 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table

## 0.132 (2026-11-30, 3470889)
- Rummy 0.132: each game has its own table (style guide Backgrounds, option B)
- Core RulesActivity: fix openLearning's comment (no longer strategy first)
- Core RulesActivity: Learn's ? pages use the standard order (Quick reminder, Full rules, Strategy tips) and label; openLearning now only leaves off the card-table colors. Affects Learn only
- Back arrow at the top of Settings, Rules and the tip page
- Looks: each app keeps its own table and card back; "Each game's own table" choice

## 0.131 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)

## 0.130 (2026-11-30, b815a0e)
- Rummy 0.130: no Menu button on the end-of-game card (the back arrow goes to the menu)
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
- Tests: shared plumbing (catalog vs modules and <queries>, release picking, update order, installer failure path, Settings, look sharing, tip ids) and the Hub grid

## 0.129 (2026-11-30, 2de8da9)
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)
- Arcade: use core's BackArrow and Confetti, drop the local copies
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

## 0.128 (2026-11-29)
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

## 0.127 (2026-11-29)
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
- Settings shows only the looks an app uses: no card backs in Puzzles, Duel, Dice or Learn; no table in Casino (its games bring their own felt) or Learn

## 0.126 (2026-11-28)
- Tiles for Pinochle, TriPeaks, Baccarat, Sumo Push, Threes, Math Facts and Balance; Learn listed (GitHub builds) with a berry tile to match its icon
- Casino: Baccarat (Player, Banker less 5%, Tie 8 to 1; house drawing rules; recent-results dots)
- Solitaire: TriPeaks (three peaks, one up or down from the waste, streaks; hint finds the longest run)
- Cards: Pinochle (partnership, bid by 10s from 200, meld card, must-beat play; Hootie plays each card out 400 ways)
- Hootie: just the advice and its reason (no "I played the hand out 400 ways")

## 0.125 (2026-11-28)
- Hootie: just the advice and its reason (no "I played the hand out 400 ways")

## 0.124 (2026-11-28)
- Hub tiles now match the app icons: Rummy red, Solitaire blue, Puzzles purple, Casino green, Duel teal, Dice gold, Kids orange
- Icons: friendly round eyes with blush, no ear tufts (they read as angry); Duel is two players facing each other

## 0.123 (2026-11-28)
- Icons: friendly round eyes with blush, no ear tufts (they read as angry); Duel is two players facing each other

## 0.122 (2026-11-28)
- New launcher icons: one cream symbol with the Mayhoo owl eyes per app, made with Gemini to Ava's style guide (art/gemini/icons/ICON_STYLE.md); short launcher labels (Cards, Rummy, Hub...)
- Hand and Foot: Hootie plays each choice two trips around the table ahead (100 ways) and scores the table; +183 pts a round over the old advice (3,000 rounds)

## 0.121 (2026-11-28)
- Hand and Foot: Hootie plays each choice two trips around the table ahead (100 ways) and scores the table; +183 pts a round over the old advice (3,000 rounds)
- Mayhoo Kids 0.1: Go Fish, Memory and Card War with twelve animal friends
- The owl is Hootie: "Hootie says", "Ask Hootie", HOOTIE over the advice box (Jena's name)

## 0.120 (2026-11-28)
- The owl is Hootie: "Hootie says", "Ask Hootie", HOOTIE over the advice box (Jena's name)

## 0.119 (2026-11-28)
- Release all eight apps: Dice listed for Play builds (Hub and every Settings list), tip_50/tip_100; Dice joins the daily Play push
- Play: daily closed-testing push script (play_daily.sh, hold list) and track tool; tip jar adds tip_50 and tip_100
- Hand and Foot: sampler for the play-it-out Owl (measuring before wiring it in)
- Spades: the Owl plays each bid and card out a few hundred ways; +23 team points a hand over the old Owl (+13 from play, +10 from bids)
- Hearts and Euchre: the Owl plays each card (and Euchre bid) out a few hundred ways; Hearts takes ~4 fewer points a hand, Euchre +0.19 team points a hand

## 0.118 (2026-11-28)
- Hearts and Euchre: the Owl plays each card (and Euchre bid) out a few hundred ways; Hearts takes ~4 fewer points a hand, Euchre +0.19 team points a hand
- Phase Rummy: the Owl plays each turn out 400 ways and says how often you make your phase; +13 per round over the old Owl (phase = 100, minus points left)

## 0.117 (2026-11-28)
- Phase Rummy: the Owl plays each turn out 400 ways and says how often you make your phase; +13 per round over the old Owl (phase = 100, minus points left)
- Rummy 500: the Owl plays each whole turn out (meld, then the best discard) and picks the best average; +13 pts/hand over the old Owl

## 0.116 (2026-11-28)
- Rummy 500: the Owl plays each whole turn out (meld, then the best discard) and picks the best average; +13 pts/hand over the old Owl
- Gin: the Owl plays each choice out 400 ways and picks the best average; beats the old Owl by 4.4 pts/hand (Oklahoma) and 3.0 (regular) over 2,000 hands

## 0.115 (2026-11-28)
- Gin: the Owl plays each choice out 400 ways and picks the best average; beats the old Owl by 4.4 pts/hand (Oklahoma) and 3.0 (regular) over 2,000 hands
- Gin: Owl weighs near-melds less, throws loose high cards early; deadwood label clear of a raised card

## 0.114 (2026-11-28)
- Gin: Owl weighs near-melds less, throws loose high cards early; deadwood label clear of a raised card

## 0.113 (2026-11-28)
- Gin: Owl discards by deadwood and the chance unseen cards help the rest of the hand
- Rummy: add regular Gin Rummy; Gin staging area label, deadwood label over the deadwood row

## 0.112 (2026-11-28)
- Rummy: add regular Gin Rummy; Gin staging area label, deadwood label over the deadwood row
- Casino: Wise Owl advice in the owl box, like every other game
- Mayhoo Dice 0.1: Hootzee, Farkle, Shut the Box, Pig and Left Right Hoot; Hub lists it (GitHub builds only)
- Oklahoma Gin: Owl keeps cards one away from a meld (pairs, suited neighbors)

## 0.111 (2026-11-28)
- Oklahoma Gin: Owl keeps cards one away from a meld (pairs, suited neighbors)
- Phase Rummy: sort the hand by number or by color

## 0.110 (2026-11-28)
- Phase Rummy: sort the hand by number or by color

## 0.109 (2026-11-28)
- Video Poker on a Gemini machine with bet chips sliding into the slot; Gin meld area, sort toggle, tap to unselect
- Fixes: Phase skip picker, DREW tag in Phase and Gin, Crazy Eights suit picker/draw animation/aces low, Video Poker any bet, Pyramid under-waste card in play

## 0.108 (2026-11-28)
- Fixes: Phase skip picker, DREW tag in Phase and Gin, Crazy Eights suit picker/draw animation/aces low, Video Poker any bet, Pyramid under-waste card in play
- Duel: add Snakes (two players or vs the Owl); catalog lists the five new games
- Casino: add Video Poker (Jacks or Better); menu: lone last tile same size
- Solitaire: add Pyramid
- Rummy: add Oklahoma Gin

## 0.107 (2026-11-28)
- Rummy: add Oklahoma Gin
- Cards: add Crazy Eights; tiles for the five new games
- Phase Rummy: Discard works while cards are staged in the phase boxes (they go back to the hand)

## 0.106 (2026-11-28)
- Phase Rummy: Discard works while cards are staged in the phase boxes (they go back to the hand)
- Puzzles: Circuits is now connect-the-pairs (colored terminals, wires can't cross, fill every square)
- Puzzles: Circuits (turn wires so every bulb is in a closed loop from + to -; shorts light nothing; 5x5 to 8x8)
- Phase Rummy: after someone goes out, everyone plays until the dealer's turn (dealer plays last); show your own score

## 0.105 (2026-11-27)
- Phase Rummy: after someone goes out, everyone plays until the dealer's turn (dealer plays last); show your own score
- Phase Rummy: the player who discards a skip chooses who loses a turn; bots skip whoever is closest to winning

## 0.104 (2026-11-27)
- Phase Rummy: the player who discards a skip chooses who loses a turn; bots skip whoever is closest to winning
- Hand and Foot: with two rows, the top row's DREW tabs peek above the card instead of covering the row below

## 0.103 (2026-11-27)
- Hand and Foot: with two rows, the top row's DREW tabs peek above the card instead of covering the row below
- Phase Rummy: phases are minimums (a set of 3 can go down as 4, a run of 4 as 5); deck count beside the deck; laid-down note above the hand

## 0.102 (2026-11-27)
- Phase Rummy: phases are minimums (a set of 3 can go down as 4, a run of 4 as 5); deck count beside the deck; laid-down note above the hand

## 0.101 (2026-11-26)
- Play builds: in-app updates (Play's flexible update, then Restart to update); Play Hub badges apps that are behind and opens their Play page
- Duel: Archery (wind per arrow, 4 rounds of 3, Gemini target and range); Duel now on Google Play; bump all seven

## 0.100 (2026-11-26)
- Duel: Archery (wind per arrow, 4 rounds of 3, Gemini target and range); Duel now on Google Play; bump all seven
- Duel 0.7: Match for two (scattered tiles, Red bottom / Blue top, pair = go again, 10 or 15 pairs from 40 Gemini pictures); steadier darts aim

## 0.99 (2026-11-26)
- One shared game list: games read the Hub's catalog, so new apps show up everywhere
- Duel 0.4: Gemini table tennis table on a wooden sports-hall floor, aligned to the court
- Duel 0.3: Gemini dartboard on a brick pub wall; Gemini wooden tic-tac-toe board with glass X and O pieces
- Duel 0.2: table tennis to 5, Tic-Tac-Toe (two players or vs the Owl), Darts 301 (pass the phone)
- Rummy 500: a meld stays in the area of whoever started it, even when the other player adds lower cards

## 0.98 (2026-11-26)
- Rummy 500: a meld stays in the area of whoever started it, even when the other player adds lower cards
- Rummy games: double-tap a card to select every card of that rank (or Phase number)

## 0.97 (2026-11-26)
- Rummy games: double-tap a card to select every card of that rank (or Phase number)
- Hand and Foot: DREW tab runs sideways up the card's lower left edge

## 0.96 (2026-11-26)
- Hand and Foot: DREW tab runs sideways up the card's lower left edge
- Hand and Foot: drawn cards get a DREW tab and stay flat; only the Owl's picks are raised

## 0.95 (2026-11-26)
- Hand and Foot: drawn cards get a DREW tab and stay flat; only the Owl's picks are raised
- Mayhoo Duel 0.1: table tennis for two on one phone, or against the Owl
- Hand and Foot pick-up: only your partner's advice, in the partner box, in their own voice

## 0.94 (2026-11-26)
- Hand and Foot pick-up: only your partner's advice, in the partner box, in their own voice
- Label GitHub builds 'Direct' instead of 'GitHub'; bump all six

## 0.93 (2026-11-26)
- Label GitHub builds 'Direct' instead of 'GitHub'; bump all six

## 0.92 (2026-11-26)
- Show GitHub or Google Play next to the version (splash and Settings); bump all six

## 0.91 (2026-11-26)
- Bump all six apps for release
- Hand and Foot: at pick-up the Owl agrees with your partner instead of repeating
- Tagline under the name on every app's menu
- Settings: our games as small icon tiles, four to a row, name and status underneath
- Play tips through Play Billing; Settings shows our games as picture tiles
- Hand and Foot: closed-pile banner stays 4 s, other banners 2.6 s
- Hand and Foot: partner's pick-up advice stays visible when the Owl is on
- Hand and Foot: drawn cards keep a NEW tab and are named when the Owl is on
- Menu owl goes back to Mayhoo Hub when it's installed
- Play large-screen and edge-to-edge warnings
- Play builds: Hub's developer heads-up banner and its permissions move to the GitHub flavor; no sponsorship reminders or Settings section on Play until Play Billing

## 0.90 (2026-11-26)
- Play builds: Hub's developer heads-up banner and its permissions move to the GitHub flavor; no sponsorship reminders or Settings section on Play until Play Billing
- Tracks: the line comes out of a tunnel at A and runs into one at B; given pieces sit on railway gravel. Hand and Foot: discards keep high cards unless someone could go out soon, with honest reasons

## 0.89 (2026-11-26)
- Tracks: the line comes out of a tunnel at A and runs into one at B; given pieces sit on railway gravel. Hand and Foot: discards keep high cards unless someone could go out soon, with honest reasons
- Hand and Foot: your partner's 'not yet' stays on screen (with why) for the rest of your turn

## 0.88 (2026-11-26)
- Hand and Foot: your partner's 'not yet' stays on screen (with why) for the rest of your turn
- Hand and Foot: books shrink to stay on one row (two smaller rows past that), and ours use the full width, so they never run into your foot or hand

## 0.87 (2026-11-26)
- Hand and Foot: books shrink to stay on one row (two smaller rows past that), and ours use the full width, so they never run into your foot or hand
- Hand and Foot: the Wise Owl's discard reason counts the copies you actually hold

## 0.86 (2026-11-26)
- Hand and Foot: the Wise Owl's discard reason counts the copies you actually hold
- Fonts: Cinzel for scores, table labels, titles and the bank; Lora for the Wise Owl's and partners' words; score rows lined up (Us: / Them:)

## 0.85 (2026-11-26)
- Fonts: Cinzel for scores, table labels, titles and the bank; Lora for the Wise Owl's and partners' words; score rows lined up (Us: / Them:)

## 0.84 (2026-11-26)
- Puzzles: Acorns (Tango-style) and Flight (Zip-style); Hoot owl pieces in HootDoku; wire-bound smaller calendar; ? at the right of the title strip; Slots shows ? on the machine instead of a title strip

## 0.83 (2026-11-26)
- Only Mayhoo Hub updates: games drop their updater, the install permission and internet access

## 0.82 (2026-11-26)
- Rules ? beside every game's title (the name opens them too); the owl sits alone by the player
- Help by the game's name: tap the name (or its ?) for the rules; Slots and Roulette drop the owl

## 0.81 (2026-11-26)
- Help by the game's name: tap the name (or its ?) for the rules; Slots and Roulette drop the owl
- Roulette: ? and the owl move above the board; board as wide as fits at its own 3:4 shape
- Advice box shows your partner: name in the label, portrait in the corner (Hand and Foot)

## 0.79 (2026-11-26)
- The Wise Owl: Gemini portrait in the corner of his advice card; 'Owl says' becomes 'Wise Owl says' everywhere

## 0.78 (2026-11-26)
- Table portraits zoom in on the face (middle 62%, a little above center); Kenji's portrait recentered
- Hand and Foot: felt name back, printed just above the draw pile

## 0.77 (2026-11-26)
- Hand and Foot: felt name back, printed just above the draw pile
- Help (?) and the Owl move down by the player: bottom right, just above your hand or chips

## 0.76 (2026-11-26)
- Help (?) and the Owl move down by the player: bottom right, just above your hand or chips
- Casino 0.55: Roulette and Craps always on matching green felt (boards feathered in); Slots on its own machine-and-payout-tray background
- Roulette keeps the board full size: Clear/Repeat sit beside Spin, the message is one line that shrinks to fit; disabled buttons fade to gray

## 0.75 (2026-11-26)
- Roulette keeps the board full size: Clear/Repeat sit beside Spin, the message is one line that shrinks to fit; disabled buttons fade to gray
- Casino 0.53: Craps takes bets from the bank only when you roll, and the table survives leaving

## 0.74 (2026-11-26)
- Suits in game text drawn as shapes (white / light red), never gray emoji; Blackjack rows stay clear of the ? and owl
- Casino 0.50: Gemini dice faces for Craps (shared in core for future dice games)

## 0.73 (2026-11-26)
- Card tables: status split into a short line plus a labeled advice card (Owl / Partner)
- Card tables: owl sits beside the ? (clear of the right seat); Hand and Foot drops the felt name

## 0.72 (2026-11-26)
- Card tables: owl sits beside the ? (clear of the right seat); Hand and Foot drops the felt name
- Gemini button plates in every app; navy-and-gold menu dialogs

## 0.71 (2026-11-26)
- Gemini button plates in every app; navy-and-gold menu dialogs
- Casino 0.48: no name printed on the felt for Slots, Roulette and Craps
- Rounded pill buttons in every app; Puzzles size list on a light panel (was dark on dark)

## 0.70 (2026-11-26)
- Rounded pill buttons in every app; Puzzles size list on a light panel (was dark on dark)
- Splash: Gemini art per app around the owl mark, name rises in with an amber rule
- Players: drop Speed; every bot plays at the same steady pace

## 0.69 (2026-11-26)
- Players: drop Speed; every bot plays at the same steady pace

## 0.68 (2026-11-26)
- Gemini card art: table surfaces, card backs, court cards, card stock; bigger players

## 0.67 (2026-11-26)
- Meet the players: a quiet link at the bottom; no hint under every face
- Player personalities change how the bots play; readable player cards

## 0.66 (2026-11-26)
- Player personalities change how the bots play; readable player cards
- Menus: 'In progress' badge, clearer resume/new choices, readable names over the art

## 0.65 (2026-11-26)
- Menus: 'In progress' badge, clearer resume/new choices, readable names over the art
- Gemini art: Hoot the owl on every tile, player portraits, support page

## 0.64 (2026-11-26)
- Gemini art: Hoot the owl on every tile, player portraits, support page

## 0.63 (2026-11-26)
- Sponsorship: no honor-system checkbox or 'did you sponsor?' prompt
- Update all installs apps one after another; player cards; Arcade and Duel coming soon

## 0.62 (2026-11-26)
- Update all installs apps one after another; player cards; Arcade and Duel coming soon
- No one-button menus: a tile with one choice just does it

## 0.61 (2026-11-26)
- No one-button menus: a tile with one choice just does it
- Math Solitaire engine draft (parked; no app yet)
- Tile art redrawn in one style; richer tile design

## 0.60 (2026-11-25)
- Tile art redrawn in one style; richer tile design
- Menus: tiles go straight into the game when there's only one choice

## 0.59 (2026-11-25)
- Menus: tiles go straight into the game when there's only one choice
- Colorful picture-tile menus in every app; Puzzles Easy/Medium/Hard; roulette wheel pop-up

## 0.58 (2026-11-25)
- Colorful picture-tile menus in every app; Puzzles Easy/Medium/Hard; roulette wheel pop-up
- Menus keep their scroll spot; HootDoku mode is clear; wrong owls get a foghorn

## 0.57 (2026-11-25)
- Menus keep their scroll spot; HootDoku mode is clear; wrong owls get a foghorn
- Bring back the faint game name on the felt, alongside the title strip

## 0.56 (2026-11-25)
- Bring back the faint game name on the felt, alongside the title strip

## 0.55 (2026-11-25)
- Game name in a slim title strip above the table, not under the cards
- Rummy 500: the card you must use from the discard pile stays selected

## 0.54 (2026-11-25)
- Rummy 500: the card you must use from the discard pile stays selected
- Sound effects across every app, with a Settings switch

## 0.53 (2026-11-25)
- Sound effects across every app, with a Settings switch
- Settings: one big 'get all our games with Mayhoo Hub', then a compact list

## 0.52 (2026-11-25)
- Settings: one big 'get all our games with Mayhoo Hub', then a compact list
- Mayhoo Puzzles: Tracks and Pipes

## 0.51 (2026-11-25)
- Solitaire: drag and drop, tap-then-tap, landscape, buttons off the table
- Mayhoo Puzzles with HootDoku
- Print the game's name on the felt in every game

## 0.50 (2026-11-25)
- People cast for the grown-up tables; animals become the Kids cast
- Mayhoo cast: 20 animal characters with fixed names and faces drawn in code, seated in every card game
- Updates: Hub checks all apps (games only check themselves without the Hub), notes for every version you skipped; release.sh writes changelog/<app>.md and keeps 3 releases per app
- Tap the table to hurry computer turns (all card games); Hand and Foot banner for new books and closed piles
- Mayhoo Solitaire app: Klondike (draw 1/3) and FreeCell (classic deal numbers), tap to move, unlimited undo, owl hints, auto-finish
- Phase Rummy in Mayhoo Rummy: our own 1-12 four-color deck with wilds and skips, ten phases, labeled phase slots, bots and owl
- Spades in Mayhoo Cards: partners, bids and nil, spades trump, bags; owl suggests bids and plays
- Mayhoo navy table and owl card backs by default; always-on Owl (double-tap or hold) gives a tip every turn

## 0.47 (2026-11-24)
- Mayhoo navy table and owl card backs by default; always-on Owl (double-tap or hold) gives a tip every turn

## 0.46 (2026-11-24)
- Casino craps: real table layout with come/don't come, place bets, big 6/8, hardways, props, horn, C&E, odds; owl explains house edge

## 0.45 (2026-11-24)
- Hand and Foot owl/bots: pick the stack whose top matches partner's rank; hold cards that match a team foot's top card

## 0.44 (2026-11-24)
- Hand and Foot owl/bots: take the stack with a red 3 on top as the hand

## 0.43 (2026-11-24)
- Release tags start with the UTC date-time so GitHub lists newest first; apps and release.sh understand both tag styles

## 0.42 (2026-11-24)
- Game over lives in the last round's card (winner, final score, record, New game / Menu) instead of a separate popup, in all four games

## 0.41 (2026-11-24)
- Rummy 500: explain why a card just taken from the pile can't be thrown back

## 0.40 (2026-11-24)
- Hand and Foot: our books line up with theirs

## 0.39 (2026-11-24)
- Hand and Foot: while picking, their books sit below Partner's stacks

## 0.38 (2026-11-24)
- Hand and Foot: foot top card shows just a big rank

## 0.37 (2026-11-24)
- Hand and Foot cards: bigger corner rank, no small corner suit

## 0.36 (2026-11-24)
- Hand and Foot: the foot's top card stays face up until it's picked up

## 0.35 (2026-11-24)
- Hand and Foot: pick your hand from two stacks with face-up top cards; Partner weighs in

## 0.34 (2026-11-24)
- Updates: check whenever an app comes to the front (30 min min gap), say when auto-update starts or fails; Hub shows Update for any installed app with a newer release

## 0.33 (2026-11-24)
- Clear button to unselect cards (Hand and Foot, Rummy 500)

## 0.32 (2026-11-24)
- Drop 'open source' claims (code repo is private)

## 0.31 (2026-11-24)
- Bigger meld cards in Rummy 500; hub rows open on tap
