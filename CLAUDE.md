Mike's Vibe Games

A personal collection of ad-free browser games, hosted on Azure Static Web Apps. Every push to main deploys automatically through GitHub Actions.

Structure
site/                  <- everything in here is published as-is
  index.html           <- home page with a card for each game
  gem-drop/            <- match-3 with power-ups (100 Moves and Zen modes)
  word-wheel/          <- Wordscapes-style crossword; levels.json holds 300 levels
  word-worm/           <- Bookworm-style; words.txt dictionary, bonus.json
  cat-corners/         <- Queens/Star Battle logic puzzle; levels inlined in index.html
  sudoku/              <- classic Sudoku; puzzles inlined in index.html
  minesweeper/         <- includes optional no-guess board generation
  solitaire/           <- Klondike, Draw 1 / Draw 3
tools/                 <- offline generators (puzzle/level builders); never deployed

Each game lives in its own folder with an index.html. Games must not share code or files unless that is a deliberate decision.

Design principles
No ads, no fake timers, no manipulative mechanics. Randomness is honest randomness: never rig drops or deals against the player.
Puzzle games guarantee a single solution solvable by logic (no forced guessing).
Phone-first: test at about 390x844. Touch targets should be comfortably tappable.
Progress saves in localStorage (wrapped in try/catch). Each game uses its own keys. Never rename existing storage keys without a migration, or players lose progress.
Dependencies
Default to plain HTML, CSS and JavaScript with no libraries or build step.
Add a library only when it clearly saves significant work or does something hard to do well by hand (e.g. a game engine, physics, pathfinding). Explain the reason before adding it.
Keep each library scoped to the game that needs it; one game's dependencies must not affect the others.
Prefer small, well-maintained libraries. Pin exact versions.
If a game needs a build step, its output must still be plain static files that deploy to Azure Static Web Apps without changes to the other games.
Testing
Serve locally before pushing, since Word Wheel and Word Worm fetch their data files and will not work from file://. For example: python -m http.server 8000 --directory site or npx serve site.
For logic changes, prefer a quick automated check (e.g. play many simulated turns and verify the board stays consistent) over eyeballing.
When changing a level or puzzle file, keep existing levels in place so players' saved progress still points at the same puzzles.
Workflow
Small fixes: commit to main with a clear message.
Bigger changes: use a branch and open a pull request. Azure creates a preview site for each PR (Free plan allows 3 at a time), which is the place to test on a phone.
Keep the home page (site/index.html) in sync when adding or renaming a game.