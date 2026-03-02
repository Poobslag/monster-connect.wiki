# Game vision

Webfishing Sudoku with CPU players. Solve relaxing puzzles with cute monster companions. Make your own companions and share them online for other people to play with. Join online communities and make friends to solve puzzles with online.

The monsters behave like real people, you learn about their lives and talk about life and get to know them. They are like real people with flaws and everyone will have their favorite monsters. They will be a snapshot of yourself at a certain point in your life. They might be annoying or boring or funny or mean.

## Progress:

  * **October 2025:** Added initial nurikabe logic, player controls, solver. There is only one puzzle. The solver is too slow and doesn't scale well.
  * **November 2025:** Major solver overhaul focused on performance and deduction quality. The solver identifies chokepoints and bifurcates less frequently. It can solve every puzzle in Nikoli's *Nurikabe 1*, solving large 14x24 puzzles in ~1700 msec.
  * **December 2025:** Added puzzle generator, which can generate 10x10s using a few simple techniques. Multiple solver improvements including chain logic and BFS optimizations. The solver can now solve large 14x24 puzzles in ~600 msec.
  * **January 2026:** Added genetic puzzle generation for larger, more complex puzzles. The overworld loads from a library of 300+ puzzles, and features a computer player who solves them alongside you, imitating a human solver.
  * **February 2026:** Enhanced simulated players with personality quirks and advanced deductions. Expanded the generator to generate more varied puzzles. Added a tutorial and shared the first private release with friends.

## Milestone 1: Core single-player prototype

_(Complete; Oct 2025 - Jan 2026)_

Procedural Nurikabe generator. Playable puzzle UI (drawing walls, marking islands, undo). Validation logic and win detection. Basic world scene that embeds one puzzle.

## Milestone 2: Seamless world integration with agents

_(Complete; Jan 2026 - Feb 2026)_

Spawn puzzles in the world instead of switching scenes. Populate the world with computer-controlled solvers. Basic pathfinding to nearby puzzles. CPU companions start, solve, or abandon puzzles.

## Milestone 3: Cozy polish and progression

_(In progress; Mar 2026 - )_

Expand world layout (movement, camera, entry zones). Explore a cutesy 2D-in-3D aesthetic like Frog Spin or Cult Of The Lamb. Simple world decorations. Gain experience from solving puzzles. Gain money from solving puzzles. Spend money on stuff. Have conversations.

Unlocks:
- Avatar colors
- Avatar cosmetics (glasses? hats? think simple, like among us or cult of the lamb)
- Puzzle passes (harder puzzles, special puzzles)
- Cheats - easier puzzles, hints, one-time 'reveal a cell' button, etc
- Emotes - facial expressions
- UI customization
- Music
- Toys - musical instruments
- Titles
- New areas
- Gifts
- Gallery pictures; I'd love this to be like a diary of who you solved puzzles with. You solve 5 puzzles and get a picture of a boat, and it has little spaces for all the people who you solved those 5 puzzles with.
- Achievements/brags; being fast, solving a big puzzle, doing a lot of puzzles, etc

This milestone won't include ALL of this -- but it will lay the groundwork for SOME of it. Stuff like an EXP / money system, and a handful of simple unlocks.

## Milestone 4: Local multiplayer

Support multiple players on one device. Multiple avatars, colors, and cursers. Shared puzzle interaction. Splitscreen play.

## Milestone 5: Online multiplayer

Allow remote players to share the same world. Network synchronization for avatars and puzzles. Lobby and room hosting/joining. Chat persistence. Supports 2-8 players.

## Milestone 6: Narrative foundation

Fully flesh out one character. Give them a unique appearance and personality. Give them unique messages for things like joining a puzzle, abandoning a puzzle, going AFK, quitting the game.

## Milestone 7: AI companion creator

Enable players to design their own characters. Editor/importer for sprites, colors, dialogue. Manage local companions: import, export, remove.

## Milestone 8: Steam integration

Connect game to steam services. Steam login and friend invites. Steam workshop upload/download for custom companions. Achievements. Storefront.