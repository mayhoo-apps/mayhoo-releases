# Mayhoo Board release notes

Newest first. The app shows the notes for every version newer than the one you have.

## 0.18 (2026-12-01, a32414e)
- 🎉 New game: Apologies. Draw a card, race your four pawns around the garden and home, bump rivals back to their nest, and ride the vines. Play the computer or pass the phone with 2 to 4 players.

## 0.17 (2026-12-01, 41216b3)
- No more New button under your thumb while you play: a game in progress shows on its menu tile, and "Start a new game" is in the drop-down under it.

## 0.16 (2026-12-01, f4c9d57)
- The board stays put when Hootie's tip opens or closes, and in Trapdoor his plan clears once an animal falls or you go your own way.

## 0.15 (2026-12-01, 5f7c123)
- 🔊 Trapdoor: a gasp when your animal falls through, a little "yay" when theirs does, and a louder trapdoor creak.
- Hootie's Trapdoor plans read as one trip per animal: "rabbit e1 to e2 to e3".

## 0.14 (2026-12-01, 4411bf2)
- 🔊 Trapdoor: the trapdoor swings open with a whoosh and a squeak, then a foghorn if it was yours or a happy ding if it was theirs.
- ✨ Drag a piece to move it, or tap it and then a square. Legal squares light up while you drag.

## 0.13 (2026-12-01, 1f48bb5)
- 🔊 A soft foghorn when the computer wins, in place of the win chime; Trapdoor's foghorn is softer.

## 0.12 (2026-12-01, a495893)
- 🔊 A softer, shorter win chime.

## 0.11 (2026-11-30, afd7588)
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

## 0.10 (2026-11-30, 90a9db3)
- Board 0.10: the light Trapdoor dog stands on a wooden base like the other animals (new Gemini carving)

## 0.9 (2026-11-30, 3ac7302)
- Board 0.9: ships Trapdoor keep-selected and Hootie's advice staying on screen (d761e0f6); 0.8 went out before it
- Board 0.8: Trapdoor keeps the animal you just moved picked up, so you can keep moving it; Hootie's advice stays on screen until your turn ends

## 0.8 (2026-11-30, b41d5ab)
- Board 0.8: ships optional Checkers jumps with must-jump as a Settings switch (e441da3f); 0.7 went out before it

## 0.7 (2026-11-30, 080bcc9)
- Board 0.7: Trapdoor setup starts with your animals in a tray under the board (tap one, then a square; Auto and Clear); the strength order and the goal show under the board while playing; the white gaps between animals' legs are now see-through
- Catalog: Arcade's blurb lists Owl Patrol first

## 0.6 (2026-11-30, 36e0438)
- Duel 0.35: Tic-Tac-Toe gets its own background (Gemini dark teal slate table, Looks.OwnBackground), so every Duel game has its own and the table picker is off; Double Take listed in Duel's games (records)
- Board 0.6: each game's Gemini scene fills the whole screen (OwnBackground), under a soft shade behind the status line and buttons, instead of the shared navy table
- Looks: apps that followed the Hub move to each game's own table
- Version bumps for core's back arrow on Settings, Rules and the tip page (4210d0d), per-game tables (c2b6286) and Learn's rules order (abd7002, 4b5f8f0): Hub 0.79, Puzzles 0.78, Duel 0.34, Learn 0.38, Numbers 0.23, Tiles 0.26, Sort 0.33, Arcade 0.6, Board 0.6

## 0.5 (2026-11-30, e718135)
- Version bumps so every tip-jar app ships in-app updates from Play (core b9d8ff4): Cards 0.108, Rummy 0.131, Solitaire 0.50, Puzzles 0.77, Casino 0.96, Duel 0.33, Dice 0.29, Numbers 0.22, Tiles 0.25, Sort 0.32, Arcade 0.5, Board 0.5
- Hub 0.78: Update in the Play Hub updates the game itself instead of opening its Play page
- Sort 0.31: Car Pool rebuilt from Duane's play; tube, parking and gallery fixes

## 0.4 (2026-11-30, 9d6d6da)
- Board 0.4: play the card games' cast (picture, name, traits; tap for their card), whose traits shape their play (Memory looks further ahead, Careful blunders less, Bold goes for jumps and pushing forward, Tricky surprises); a beat before they move and each jump of a chain shown in turn; kings are stacked checkers with a gold crown; pieces that must jump are ringed; Settings house rule: must jump (default on)
- Hub 0.77: the Play Hub offers Get for apps on Play's internal track (Arcade, Board)
- Screenshot sweep: each run writes to its own folder and moves it into build/shots/<app> in one step; the sheet skips pictures that vanish or can't be read
- Board: ShotsTest pictures a mid-game and a finished game of Checkers, Chess and Trapdoor
- Screenshot sweep: each game's real rules page at full length, a game in progress and its end (engine card games), no blank shared rules screen; sheet links can show one app (#cards)
- Play Hub: turn Test builds on by itself on an internal-track phone
- Play Hub: "Test builds" switch shows Update for internal-track versions

## 0.3 (2026-11-30, b1288d5)
- Casino 0.94: payouts exact to the cent; Craps come odds and hardways off on the come-out
- Catalog blurbs: Puzzles adds Lot Escape, Kids lists all five games
- Core tests green again: the tip page test's stand-in tip jar no longer leaks
- Tip page (Play builds): one full-width button per price, so $19.99 never wraps
- Screenshot sweep: every app's ShotsTest pictures its menu and every screen off the phone; tools/shots.py makes one contact sheet
- Board 0.3: ships the half-volume computer move sounds
- Board 0.2: Hootie's moves and steps sound at half volume (Sfx.playComputer)

## 0.2 (2026-11-30, 23f0e5b)
- Tests: Pinochle meld table, bidding, must-beat play and hand scoring
- Tests: Crazy Eights, Spades, Pyramid and TriPeaks rules against their How to play text
- Board 0.2: the animal game is Trapdoor (our own name and rules text; Duane 11/30), so Board has tips and Sponsor links again; Arimaa name, notices and links removed. Core: Catalog blurb and tile id (trapdoor); docs updated
- Tests: Craps payout tables, and saved card games load the same table (including saves from this build)
- Board: back arrow and win confetti from core's shared BackArrow and Confetti; Board's house-rule gaps are all closed
- Rules screen: the "Colors on the table" legend only in Cards and Rummy
- Puzzles 0.74: sounds play through core Sfx (no own SoundPool)
- Core: every Play app in LATEST_CODES, shared BackArrow/Confetti/EndPanel, tidy <queries>
- How to play: rules text checked against the code in every app, and Hootie wording everywhere
- Tests: rules for Klondike, FreeCell, Pig, Shut the Box, Sumo Push, table tennis, Lot Escape and Blackjack
- Board: house rules: tap to hurry (finishes a slide or Hootie's whole turn), no Menu button, tile color matches the icon (#425460), Board in core <queries> (core: affects every app's package visibility list)
- Numbers 0.19: app color is #0E7AB6 everywhere (core GameTile tile color changed to match the launcher icon; affects the Numbers tile in every app's Our other games and the Hub); house-rules known gaps for Numbers cleared

## 0.1 (2026-11-30)
- Board 0.1: drop-down says Easy, Medium, Hard or 2 players (fits); no link button beside Ready on the Arimaa setup (the link is on the rules page); Board listed as available in the Hub catalog
- Sort 0.24: house style end buttons (Next level gold, Try a harder one purple, no Menu button); button bar keeps its height
- Rules pages: web addresses are tappable links (Board's Arimaa notice links to www.arimaa.com)
- Board 0.1: the animal game is Arimaa (free license from Arimaa.com, Section 3), so Board has no tips or sponsor links; About Arimaa in Settings and rules, arimaa.com button; pieces were drawn see-through (paint alpha), now solid with a contrast rim; bigger move dots; shorter level names; Arimaa buttons stay in place
- Sort 0.23: menu tiles match their drop-down colors; Car Pool engine and screen (not on the menu yet)
- Board 0.1: new Mayhoo Board app (slate #37474F) with Checkers, Chess and Trapdoor (our push-and-pull animal game); vs Hootie Easy/Medium/Hard or 2 players, undo, Hootie hints with reasons, Gemini carved pieces, tiles, splash and pawn icon
- Arcade 0.1: new Mayhoo Arcade app with Crowd Run and Crowd Clash
- Sort 0.21: a tap never crowds the road's last spot: when a group won't fit with room to spare, only enough pairs leave to keep one spot free (Duane: pull them out 2 at a time)
- Sort 0.20: cars join the road in single file behind pairs already passing, sized from the drawn cars, so they never stack on top of each other
- Sort 0.20: Parking locked garages (one from level 8, two from level 20) that open once enough other garages close, a red flashing road edge when the road is nearly full, and a much faster level builder
- Hub catalog: Learn blurb names its games and the memory techniques it uses
- Sort 0.16: Parking cars can park in the garage straight across the road from the one they left (before, a tie in road position sent them round the loop and back home)

