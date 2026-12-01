# Mayhoo Arcade release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.19 (2026-12-01, c1b4867)
- 🎉 New game: Hoot Maze. Steer Hoot round a hedge maze eating seeds while cats prowl, and chase them with a golden acorn.
- 🎉 New game: Spiral Drop. Turn the tower so the bouncing ball drops through the gaps, and set it on fire to smash through.
- 🎉 New game: Slice Fest. Swipe to slice the tossed fruit, go for combos, and steer clear of the bombs.
- 🎉 New game: Hootie Dash. Run the snowy path: swipe to change lanes, jump logs, duck branches and grab acorns.
- 🎉 New game: Flutter Owl. Tap to flap Hoot through the gaps in the trees and grab the acorns.
- 🎉 New game: Acorn Breaker. Bat an acorn off a branch to break walls of nest bricks, with power-ups.

## 0.18 (2026-12-01, 1f48bb5)
- ✨ Leave a level part way, with the back arrow or a swipe, and Continue picks it up right where you were.
- A swipe from the screen edge no longer quits a game by accident: it pauses and asks whether to keep playing.

## 0.16 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.

## 0.15 (2026-11-30, 563d82d)
- 🎨 The snow and dirt paths now run all the way to the horizon and fade into the distance.

## 0.14 (2026-11-30, e1d1e7c)
- 🎨 Smoother snow and dirt paths in Crowd Run and Crowd Clash, lined with snow piles and weeds, with no stretching at the bottom of the screen.

## 0.13 (2026-11-30, 218e533)
- Arcade 0.13: a trampled snow path for Crowd Run and a dirt path for Crowd Clash

## 0.12 (2026-11-30, afd7588)
- Version bumps so every tip-jar app's Play build drops fragment 1.1.0 (9544d6cd)
- Sort 0.45: Parking road holds 12 cars (6 pairs) and a tap may fill it right up
- Puzzles 0.83: Ava's layout: tools right under the board, Start over is a broom beside the "?", hold Undo to rewind (Duane)
- Hub 0.83: tap the owl to check for updates now
- Core ToolBar + IconButton: puzzle tools as icons, not words (Duane); Puzzles 0.82 uses them
- Puzzles 0.81: Lot Escape is now Gridlock (Duane); 'Escape the Lot' is kept for a future one-exit game

## 0.11 (2026-11-30, 4a4228c)
- Numbers 0.26: the Figures tip links the word "article" to Duane's Nerdle article instead of showing the address. Core: RulesActivity shows [word](https://…) in rules and tips as a tappable word (every app)
- Arcade 0.11: a box only squishes the people in its path; the shot stream is a little wider
- Arcade 0.11: Crowd Clash: red people fight hand to hand when they reach you, unfinished boxes squish, a tight stream of shots
- Numbers 0.24: Hootie no longer gives Figures tiles away: before the first guess he suggests an opener, after that an equation that fits every color so far (never the answer); rules say so; the first "Duane's pair" tip links his Nerdle article. Core: RulesActivity makes web addresses in Strategy tips tappable too (every app)
- Learn 0.40: Settings has a For grown-ups button: a birth-year check (18+) opens Settings again with Mayhoo Hub, the other apps and the tip page (core SettingsActivity, Mayhoo.familyApp only; affects Learn only)
- Settings: "Your games" is just the record (core, every game app)

## 0.10 (2026-11-30, 406cbae)
- Arcade 0.10: Crowd Clash starts busy: +1s, a x2 flag and a small group already close

## 0.9 (2026-11-30, b41d5ab)
- Arcade 0.9: Crowd Clash: every red person you leave standing reaches you, and the giant's club always lands

## 0.8 (2026-11-30, e784d36)
- Arcade 0.8: ships Owl Patrol first on the menu (2230b374); 0.7 went out before it

## 0.7 (2026-11-30, b75c28b)
- Arcade 0.7: Crowd Clash play-test 2: smoother big crowds, shots hit where they land, deep red crowds, harder

## 0.6 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Looks: apps that followed the Hub move to each game's own table
- Version bumps for core's back arrow on Settings, Rules and the tip page (4210d0d), per-game tables (c2b6286) and Learn's rules order (abd7002, 4b5f8f0): Hub 0.79, Puzzles 0.78, Duel 0.34, Learn 0.38, Numbers 0.23, Tiles 0.26, Sort 0.33, Arcade 0.6, Board 0.6

## 0.5 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes
- Arcade: Crowd Clash's start hint says fire flags, not ×2 (the first flag can be ×3)

## 0.4 (2026-11-30, 449be14)
- Arcade 0.4: Crowd Clash becomes stand-and-defend (Duane's design)

## 0.3 (2026-11-30, 5e14bd6)
- Arcade 0.3: Duane's play-test: charging round crowds, a club-swinging giant, Owl Patrol follows the finger
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Arcade shots: mid-game and end pictures for Crowd Run, Crowd Clash and Owl Patrol
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions

## 0.2 (2026-11-30, b1288d5)
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps
- Screenshot sweep: every app's ShotsTest pictures its menu and every screen off the phone; tools/shots.py makes one contact sheet
- Arcade 0.2: no end-of-game Menu button (the back arrow covers it); core BackArrow/Confetti
- Sound: computer players' moves at half volume (cardui CardSounds, Sfx.COMPUTER)
- Tests: shared plumbing (catalog vs modules and <queries>, release picking, update order, installer failure path, Settings, look sharing, tip ids) and the Hub grid
- Tests: Pinochle meld table, bidding, must-beat play and hand scoring
- Tests: Crazy Eights, Spades, Pyramid and TriPeaks rules against their How to play text
- Board 0.2: the animal game is Trapdoor (our own name and rules text; Duane 11/30), so Board has tips and Sponsor links again; Arimaa name, notices and links removed. Core: Catalog blurb and tile id (trapdoor); docs updated
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)

## 0.1 (2026-11-30)
- Arcade 0.1: the invader game becomes Owl Patrol (owls defend the garden from bugs)
- Arcade 0.1: Star Swarm, the invader shooter
- Arcade 0.1: Gemini art in the games
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog
- Arcade 0.1: Crowd Run grinders, − and ÷ gates from level 1, every level finishable
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Arcade 0.1: Crowd Run's first levels forgive a crowd that never steers
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash

