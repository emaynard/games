# Games site (emaynard/games)

Static browser games hosted on GitHub Pages: https://emaynard.github.io/games/
Deploys from branch `main`, folder `/`. There is no build step.

## Layout
- `index.html` is the menu page, with one card per game.
- `<game-name>/index.html` is one game per folder, ideally a single self-contained file (inline CSS and JS).
- `.nojekyll` must stay in the repo root.

## Rules
- Plan first: for any new game or larger change, show a short plan and wait for approval before writing code.
- Menu links are relative (`xmas-tree-game/`, never `/xmas-tree-game/`) so they work under `/games/`.
- To add a game: create the folder with an `index.html`, then copy an existing card in the root `index.html`.
- Games must work on a phone: touch or pointer input, no hover-only controls, layout fits a narrow screen.
- Avoid external dependencies. The only allowed one so far is the Google Fonts title font in xmas-tree-game, which has a serif fallback.
- After pushing, check the live URL loads (Pages can take a minute or two).

## xmas-tree-game: "Roll & Trim the Tree"
Pass-the-device game for 1-4 players on one device.
- Each player has their own 400x520 logical canvas (scaled for device pixel ratio). Input uses pointer events.
- Die roll: 1 trunk (brown), 2 tree (green), 3 star (yellow), 4 ornaments (random blue, green, silver, red), 5 lights (twinkling blue and white), 6 presents (random colors, about half with ribbon and bow).
- Each part needs a minimum amount of drawing before Done unlocks (`COMP[n].target`: trunk 80 px, tree 560 px, star 150 px, 6 ornaments, 22 bulbs, 3 presents).
- Rolling a part you already finished skips your turn. First to finish all six wins.
- Game state is plain JSON in the variable `S` (players, `cur`, `phase`, `roll`, `draft`, `winner`, `award`, `quip`). Phases: `roll`, `rolling`, `skip`, `draw`, `won`.
- Render layer order is trunk, tree, lights, ornaments, star, presents (`ORDER`).
- The win screen (`#win`) is a full-screen overlay: drumroll reveal, fireworks and confetti on the `#fx` canvas, a jingle (WebAudio, mute button), the winner's tree, stats, and a results board. Tapping a player's row expands their tree and stats.
- `window.claude?.hot` snapshot/ready calls at the bottom are for the Claude artifact host. They do nothing elsewhere and are safe to leave.

## anime-avatar-generator
Notes to be added once the game is in the repo.
