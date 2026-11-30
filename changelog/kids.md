# Mayhoo Kids release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.41 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Kids 0.41: crayon back arrow top left on Settings and How to play (Kid.backButton)
- Core RulesActivity: fix openLearning's comment (no longer strategy first)
- Core RulesActivity: Learn's ? pages use the standard order (Quick reminder, Full rules, Strategy tips) and label; openLearning now only leaves off the card-table colors. Affects Learn only
- Back arrow at the top of Settings, Rules and the tip page
- Looks: each app keeps its own table and card back; "Each game's own table" choice
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Kids shots: a mid-game and a win picture for each of the five games (ShotsTest.extraScreens)

## 0.40 (2026-11-30, b1288d5)
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Kids 0.40: fix Go Fish crash on open (about 1 deal in 6): a dealt pair could be shown before the table was first drawn, and Table.spot read the animal seats only onDraw fills; seats are now worked out on demand. GoFishOpenTest opens 40 new games without drawing (failed before the fix); ShotsTest no longer skips Go Fish
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps
- Screenshot sweep: every app's ShotsTest pictures its menu and every screen off the phone; tools/shots.py makes one contact sheet
- Kids 0.39: grown-ups part of Settings gets one link out, "Grown-ups: try our other apps in Mayhoo Hub" (Open Mayhoo Hub, or its Play page); no app tiles, no Casino; the link to the shared Settings screen (which lists every app) is gone. house_rules 'no way out' now allows the Hub only in KidsSettingsActivity (behind the lock); Kids guide updated

## 0.38 (2026-11-30, cdbd5e4)
- Kids 0.38: nothing jarring: the win tune is just the chord and sparkles (about 1 s, 4 dB quieter); animals' move sounds play at half volume (core Sfx.COMPUTER) in Go Fish, Old Maid, Card War and Memory
- Sound: computer players' moves at half volume (cardui CardSounds, Sfx.COMPUTER)
- Tests: shared plumbing (catalog vs modules and <queries>, release picking, update order, installer failure path, Settings, look sharing, tip ids) and the Hub grid

## 0.37 (2026-11-30, 2de8da9)
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)
- Kids 0.37: back arrow (round crayon ‹ in the title strip, back to the Kids menu, never the Hub), no Menu button on the end panel (Play again only), shared core confetti on a win; Kids now passes every house-rules check (known lines dropped, Kids guide updated)
- Rules screen: the "Colors on the table" legend only in Cards and Rummy
- Puzzles 0.74: sounds play through core Sfx (no own SoundPool)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- Kids 0.36: tap to hurry (house rule): a tap during the animals' turns (Go Fish, Old Maid, Memory) makes every wait 5x shorter and skips their lines (follow-ups still run); normal again on your turn. Drops the fixed kids lines from house_rules_known.txt
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared
- Docs: Kids guide called out on its own, with "no way out without a grown-up" (no Mayhoo owl to the Hub) first; Board tips follow the Arimaa rename
- Learn 0.35 (Families): the menu owl no longer opens Mayhoo Hub (which shows Casino and the tip page), and the Settings gear (every link out: Hub, sponsor) opens only after a grown-ups check, a neutral birth-year question (core Ui.FamilyApp)

## 0.35 (2026-11-30, ebe8818)
- Kids 0.35: the menu header no longer links to Mayhoo Hub (the Hub shows Casino and the tip page; every way out of Kids is behind the grown-ups lock); the header shows Hoots instead of the grown-up owl mark
- DropTest: replay the found solution for real, check the old 120 deals too, and bound careless play both ways
- DropTest: check every level the game deals can be finished, instead of requiring a simple greedy player to win 80%
- Sort 0.26: a color with its own P garage only closes there
- Hub 0.74: Mayhoo Arcade in the catalog (Crowd Run, Crowd Clash, Owl Patrol)
- Arcade 0.1: the invader game becomes Owl Patrol (owls defend the garden from bugs)
- Arcade 0.1: Star Swarm, the invader shooter
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog

## 0.34 (2026-11-30)
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)
- Kids 0.34: games resume where you left off (Go Fish, Old Maid, Memory, Card War, Spot the Match) via core GameStore; the menu tile shows a Playing sticker and asks Keep playing or New game
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)

## 0.33 (2026-11-29)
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

## 0.32 (2026-11-29)
- Kids 0.32: Bruno's voice plays 1.15x (was 0.95x): quicker and a little higher, still the deep bear voice
- Sort 0.4: every Blaster column starts with a blaster that can shoot; Picture Snap adds Pictured Rocks, Miners Castle, Tahquamenon Falls, Spartan Stadium and the Detroit skyline (90 pictures)
- Sort 0.4: Blaster sort blasters ride a belt round the picture and shoot straight in at their color; leftovers park in 5 holding spots (tap to send again; full spots = stuck). Picture Snap has 85 pictures (63 new Gemini photos incl. Christmas, snow, beaches, a restaurant wall, marina, Lake Michigan, Mackinac Island and bridge, Sleeping Bear, South Manitou lighthouse)
- Play Hub lists Numbers, Tiles, Sort, Learn and Kids (they're on Google Play now)
- Play Hub shows Update as soon as Play has a newer game: play_daily.sh publishes play-versions.json, the Hub reads it (falls back to the versions it was built with)

## 0.31 (2026-11-29)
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

## 0.30 (2026-11-28)
- Kids 0.30: Hoots the baby owl is the Kids helper instead of grown-up Hootie: new Gemini sticker art (matches the owl card back) and a young voice (Gemini Zephyr, 208 clips re-recorded); "Hoots says:"
- Kids 0.29: cuter card backs (Gemini, sticker style: one big smiling owl, fish, rainbow or rocket on a calm color)

## 0.29 (2026-11-28)
- Kids 0.29: cuter card backs (Gemini, sticker style: one big smiling owl, fish, rainbow or rocket on a calm color)
- Tiles for Pinochle, TriPeaks, Baccarat, Sumo Push, Threes, Math Facts and Balance; Learn listed (GitHub builds) with a berry tile to match its icon
- Casino: Baccarat (Player, Banker less 5%, Tie 8 to 1; house drawing rules; recent-results dots)
- Solitaire: TriPeaks (three peaks, one up or down from the waste, streaks; hint finds the longest run)
- Cards: Pinochle (partnership, bid by 10s from 200, meld card, must-beat play; Hootie plays each card out 400 ways)
- Kids 0.28: redrawn Old Maid skunk with one tail (Gemini drew two)

## 0.28 (2026-11-28)
- Kids 0.28: redrawn Old Maid skunk with one tail (Gemini drew two)
- Kids 0.27: Old Maid starts by showing the skunk card big while Hootie explains it has no match

## 0.27 (2026-11-28)
- Kids 0.27: Old Maid starts by showing the skunk card big while Hootie explains it has no match
- Kids 0.26: Old Maid ending: the skunk card flies out big from whoever had it, wiggles, "Ribbit had the skunk!", and the skunk giggles (Gemini clip) before the results

## 0.26 (2026-11-28)
- Kids 0.26: Old Maid ending: the skunk card flies out big from whoever had it, wiggles, "Ribbit had the skunk!", and the skunk giggles (Gemini clip) before the results
- Kids 0.25: Old Maid cards sit side by side when they fit, so every word shows; the odd last menu tile keeps its size (checked on the Pixel 8a)

## 0.25 (2026-11-28)
- Kids 0.25: Old Maid cards sit side by side when they fit, so every word shows; the odd last menu tile keeps its size (checked on the Pixel 8a)

## 0.24 (2026-11-28)
- Kids 0.24: Go Fish and Old Maid show each animal's hand as a little fan of face-down cards instead of a number
- Kids 0.23: Old Maid with our own picture cards (10 pairs from the Kids pictures, word under each) and a silly Gemini skunk as the odd card; you and two animals; your turn fans out the other player's cards to tap; pairs show and fly to the pile; spoken lines in Gemini voices

## 0.23 (2026-11-28)
- Kids 0.23: Old Maid with our own picture cards (10 pairs from the Kids pictures, word under each) and a silly Gemini skunk as the odd card; you and two animals; your turn fans out the other player's cards to tap; pairs show and fly to the pile; spoken lines in Gemini voices

## 0.22 (2026-11-28)
- Kids 0.22: Spot the Match speech bubble is drawn on top of the cards and always comes from the animal
- Kids 0.21: Card War lines are plainer: My card wins!, Your card wins!, Lucky me! (dropped Mine is bigger, Yours is bigger, Ooh a big one)

## 0.21 (2026-11-28)
- Kids 0.21: Card War lines are plainer: My card wins!, Your card wins!, Lucky me! (dropped Mine is bigger, Yours is bigger, Ooh a big one)
- Kids 0.20: Spot the Match takes a tap on the matching picture on either card

## 0.20 (2026-11-28)
- Kids 0.20: Spot the Match takes a tap on the matching picture on either card
- Kids 0.19: Spot the Match has one puzzle: you and the animal race to find the picture on YOUR card and the middle card (the animal's own small card was confusing)

## 0.19 (2026-11-28)
- Kids 0.19: Spot the Match has one puzzle: you and the animal race to find the picture on YOUR card and the middle card (the animal's own small card was confusing)
- Hootie: just the advice and its reason (no "I played the hand out 400 ways")
- Kids 0.18: Card War ties play out step by step: the two same cards stay up, the animal says Card war!, your tap lays one card face down and one face up on each side, the animal says who won, then every card flies to the winner's pile (pile counts change when they land)

## 0.18 (2026-11-28)
- Kids 0.18: Card War ties play out step by step: the two same cards stay up, the animal says Card war!, your tap lays one card face down and one face up on each side, the animal says who won, then every card flies to the winner's pile (pile counts change when they land)

## 0.17 (2026-11-28)
- Kids 0.17: shared cheer lines (Lines.java) across all four games: animals cheer your matches, pairs, wins and finds, and say a happy word for their own, never twice in a row
- Kids 0.16: Spot the Match gets harder by level (Easy 3 pictures a card, Medium 4, Hard 6; planes of order 2, 3, 5, at most 14 cards); 15 cheers and 8 found-it lines, never twice in a row (1,285 new Gemini clips)

## 0.16 (2026-11-28)
- Kids 0.16: Spot the Match gets harder by level (Easy 3 pictures a card, Medium 4, Hard 6; planes of order 2, 3, 5, at most 14 cards); 15 cheers and 8 found-it lines, never twice in a row (1,285 new Gemini clips)
- Kids 0.15: in Memory Hootie names each picture as it turns over ("A star!", "Another star! Yay, a match!", "A teddy bear! Not a match."); tiles stay up until he's done; 105 new Gemini clips

## 0.15 (2026-11-28)
- Kids 0.15: in Memory Hootie names each picture as it turns over ("A star!", "Another star! Yay, a match!", "A teddy bear! Not a match."); tiles stay up until he's done; 105 new Gemini clips
- Kids 0.14: Hootie says "Okay, it's your turn now!" when play comes back to you (Go Fish, Memory); Gemini clip

## 0.14 (2026-11-28)
- Kids 0.14: Hootie says "Okay, it's your turn now!" when play comes back to you (Go Fish, Memory); Gemini clip
- Kids 0.13: Go Fish shows the out-of-cards rule: when a hand runs empty, the new card flies from the pond and the message says why (it used to just appear)

## 0.13 (2026-11-28)
- Kids 0.13: Go Fish shows the out-of-cards rule: when a hand runs empty, the new card flies from the pond and the message says why (it used to just appear)
- Kids 0.12: in Go Fish your matching card stays in your hand until the new card lands, then the two make the pair

## 0.12 (2026-11-28)
- Kids 0.12: in Go Fish your matching card stays in your hand until the new card lands, then the two make the pair
- Kids 0.11: the Go Fish pond's water is drawn at full strength (it was faded to 20%) and the cards spread across it

## 0.11 (2026-11-28)
- Kids 0.11: the Go Fish pond's water is drawn at full strength (it was faded to 20%) and the cards spread across it
- Kids 0.10: Go Fish waits for each line to be said (question, then answer, then the card moves); the pond is a pool of water with the cards scattered face down in it

## 0.10 (2026-11-28)
- Kids 0.10: Go Fish waits for each line to be said (question, then answer, then the card moves); the pond is a pool of water with the cards scattered face down in it
- Kids 0.9: recorded Gemini voices (1,159 clips, gemini-2.5-flash-preview-tts: five animal voices + Hootie, made by tools/sound/kids_voices.py); Hootie explains the rules for the moment in every game; steady two-line message box

## 0.9 (2026-11-28)
- Kids 0.9: recorded Gemini voices (1,159 clips, gemini-2.5-flash-preview-tts: five animal voices + Hootie, made by tools/sound/kids_voices.py); Hootie explains the rules for the moment in every game; steady two-line message box
- Kids 0.8: Go Fish shows every card move: dealt pairs show, slide together and fly to the pairs pile; handed-over cards fly from the animal; fished cards fly from the pond; new pairs fly to the pile with a sound (pair counts tick up when they land)

## 0.8 (2026-11-28)
- Kids 0.8: Go Fish shows every card move: dealt pairs show, slide together and fly to the pairs pile; handed-over cards fly from the animal; fished cards fly from the pond; new pairs fly to the pile with a sound (pair counts tick up when they land)
- Hub tiles now match the app icons: Rummy red, Solitaire blue, Puzzles purple, Casino green, Duel teal, Dice gold, Kids orange
- Kids 0.7: gentler animal voices (pitch 0.8-1.25, speed 0.82-1.1); the extreme pitches sounded strange

## 0.7 (2026-11-28)
- Kids 0.7: gentler animal voices (pitch 0.8-1.25, speed 0.82-1.1); the extreme pitches sounded strange
- Kids 0.6: grown-ups lock says what to do: 'For grown-ups', a one-line instruction, and the number in big words above the buttons

## 0.6 (2026-11-28)
- Kids 0.6: grown-ups lock says what to do: 'For grown-ups', a one-line instruction, and the number in big words above the buttons

## 0.5 (2026-11-28)
- Kids 0.5: kids' own How to play page (game picture, five big numbered steps in crayon boxes on the game's scene, Read it to me, Let's play!) instead of the grown-up rules screen
- Kids 0.5: each animal speaks with its own phone voice (offline English voices), plus its own pitch and speed
- Kids 0.5: playful menu and Settings background (grape-to-ocean night with glows, crayon squiggles, confetti and stars); Spot the Match pictures no longer overlap; shorter star line on the menu
- Kids 0.5: Spot the Match; 35 cartoon pictures (Memory and Spot pick fresh ones each game); stars shown on the menu and unlock four kid card backs; Card War animals talk; readable grown-ups question
- Kids 0.4: Memory uses cartoon pictures (Gemini: ball, banana, car, cupcake, fish, star, strawberry, sun; six per game); new kids win tune (marimba run + bells, synthesized by tools/sound/kids_win.py) for every ending, with Hootie cheering out loud
- Kids 0.3: Go Fish plays with pairs (they go down right away); silly animal voices say every line ("Bananas, got any sixes?", "Do you have any fives?"); rank names in words

## 0.2 (2026-11-28)
- New launcher icons: one cream symbol with the Mayhoo owl eyes per app, made with Gemini to Ava's style guide (art/gemini/icons/ICON_STYLE.md); short launcher labels (Cards, Rummy, Hub...)
- Hand and Foot: Hootie plays each choice two trips around the table ahead (100 ways) and scores the table; +183 pts a round over the old advice (3,000 rounds)

## 0.1 (2026-11-28)
- Kids: Card War cards stack and fit any phone, piles stay on screen; Go Fish name and card-count pills no longer overlap (checked on the Pixel 8a)
- Mayhoo Kids 0.1: Go Fish, Memory and Card War with twelve animal friends
- The owl is Hootie: "Hootie says", "Ask Hootie", HOOTIE over the advice box (Jena's name)
- Release all eight apps: Dice listed for Play builds (Hub and every Settings list), tip_50/tip_100; Dice joins the daily Play push
- Play: daily closed-testing push script (play_daily.sh, hold list) and track tool; tip jar adds tip_50 and tip_100
- Hand and Foot: sampler for the play-it-out Owl (measuring before wiring it in)
- Spades: the Owl plays each bid and card out a few hundred ways; +23 team points a hand over the old Owl (+13 from play, +10 from bids)
- Hearts and Euchre: the Owl plays each card (and Euchre bid) out a few hundred ways; Hearts takes ~4 fewer points a hand, Euchre +0.19 team points a hand
- Phase Rummy: the Owl plays each turn out 400 ways and says how often you make your phase; +13 per round over the old Owl (phase = 100, minus points left)
- Rummy 500: the Owl plays each whole turn out (meld, then the best discard) and picks the best average; +13 pts/hand over the old Owl
- Gin: the Owl plays each choice out 400 ways and picks the best average; beats the old Owl by 4.4 pts/hand (Oklahoma) and 3.0 (regular) over 2,000 hands
- Gin: Owl weighs near-melds less, throws loose high cards early; deadwood label clear of a raised card

