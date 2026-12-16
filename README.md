# Clickomania!

Two single-page, zero-dependency Clickomania (also known as SameGame or Chain Shot) puzzle games written in pure HTML, CSS and JavaScript. Both are styled after the classic Windows XP program: a blue title bar, a beige icon toolbar and a black grid of flat, colored tiles.

> Inspired by the original **Clickomania!** by Matthias Schüssler: <https://www.clickomania.ch/click/ClassicClick.html>
>
> This is an independent fan re-implementation. It is not affiliated with or endorsed by the original author, and it contains no code or assets from the original program.

## Files

| File | What it is |
| --- | --- |
| [`Clickomania.html`](Clickomania.html) | **Classic Clickomania.** A full board of stones that you clear by clicking groups. The falling blocks mode is available as an option. |
| [`ClickomaniaTetris.html`](ClickomaniaTetris.html) | **Clickomania Tetris.** The same game with the **falling blocks** mode switched on by default: random colorful Tetris pieces drop from the top and you clear space by clicking groups. |

Both files are fully self-contained. Open either one in a browser, no server or build step needed. Both share the same code, so every option below works in both files; only the default mode differs.

## Features

- Single file per game, no build step, no libraries, no network requests
- Classic Clickomania rules with score, undo and redo
- **Falling blocks mode** with Tetris-style pieces (see [Clickomania Tetris](#clickomania-tetris-clickomaniatetrishtml))
- 3 to 8 colors (default: 5)
- 5 board sizes (default: 10 × 17)
- Hover preview of the group you are about to remove, with its size and points
- Best score saved per mode, color count and board size (in `localStorage`)
- Responsive: the board scales to fit desktop and mobile screens, with on-screen buttons for touch in falling mode
- Keyboard accessible, with labeled tiles for screen readers
- Light and dark desktop background that follows the system setting

## Classic mode (`Clickomania.html`)

### How to play

1. Click a group of **two or more** touching stones of the same color. "Touching" means up, down, left or right, not diagonal.
2. The group disappears. Stones above it fall down, and when a column is completely empty, the columns to its right slide left.
3. Keep going until the board is empty or no group of two or more is left.

### Scoring

| Event | Points |
| --- | --- |
| Remove a group of *n* stones | (n − 2)² |
| Clear the whole board | +1000 bonus |
| Stuck with stones left | −2 per remaining stone (score never drops below 0) |

A group of 2 scores 0, so the points come from making large groups: 5 stones = 9, 10 stones = 64, 20 stones = 324.

## Clickomania Tetris (`ClickomaniaTetris.html`)

This version adds a Tetris-like twist. The board does not start full. Instead, random colorful pieces keep arriving from the top, and you decide both where to place each piece and which groups to clear to make room.

### How to play

1. The board starts partly filled at the bottom, with empty space above.
2. When there is enough empty room at the top, a random piece appears and falls slowly. The pieces are the seven standard Tetris shapes: I, O, T, S, Z, J and L.
3. Each block of a piece gets its own random color. Move and rotate the piece to put it where it will form good groups. A faint outline shows where it will land.
4. When the piece lands, its blocks become ordinary stones, and any part hanging over a gap drops down.
5. At any time, click groups of two or more touching same-colored stones to clear them, exactly as in classic mode. Clearing stones makes space for the next piece.
6. If the stack is too high for a new piece, the game waits for you to clear space. The game ends when no piece fits **and** there is no group left to click.

### Controls

| Keys | Action |
| --- | --- |
| `←` / `→` (or `A` / `D`) | Move the piece left / right |
| `↑` (or `W` / `R`) | Rotate the piece |
| `↓` (or `S`) | Move the piece down one row |
| `Space` | Drop the piece straight down |
| Mouse / tap | Click a group of stones to clear it |

On touch screens, use the button row under the board: ◀ ▶ ⟳ ▼ ⤓ (left, right, rotate, down, drop).

### Rules specific to this mode

| Topic | Behavior |
| --- | --- |
| Spawning | A piece appears only if the top four rows are empty across the piece's width, at a random free position |
| Scoring | Same as classic: (n − 2)² per group. There is no clear-the-board bonus and no leftover-stone penalty |
| Game over | No piece can spawn and no group of two or more stones is left |
| Undo / redo | Disabled (the falling piece cannot be rewound). Restart still works |
| Pausing | The game pauses while any dialog is open or the browser tab is hidden |
| Speed | Slow (1.0 s per row), Normal (0.65 s, default) or Fast (0.35 s), set in Options |
| Best score | Saved separately from classic mode for each color count and board size |

### Switching modes

Both files share the same Options dialog (gear icon). Set **Mode** to *Classic* or *Falling blocks* and choose a **Fall speed**, then press OK to start a new game. `ClickomaniaTetris.html` simply starts in *Falling blocks*, and `Clickomania.html` starts in *Classic*.

## Toolbar

| Button | Action |
| --- | --- |
| ▦ | New game (new random board) |
| ⟲ | Restart the current board from the beginning |
| ↶ | Undo (classic mode, unlimited) |
| ↷ | Redo (classic mode) |
| ⚙ | Options: colors, board size, mode and fall speed, then starts a new game |
| ! | Statistics: score, stones left, best score |
| ? | How to play |
| *i* | About |

### Keyboard shortcuts (all modes)

| Keys | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Move between stones and buttons |
| `Enter` / `Space` | Click the focused stone or button |
| `Ctrl/Cmd + Z` | Undo (classic mode) |
| `Ctrl/Cmd + Y` | Redo (classic mode) |
| `Esc` | Close the open dialog |

## Options

| Option | Values | Default |
| --- | --- | --- |
| Colors | 3, 4, 5, 6, 7, 8 | 5 |
| Board size | Small 8 × 12, Default 10 × 17, Wide 15 × 10, Large 15 × 20, Huge 20 × 25 | Default 10 × 17 |
| Mode | Classic, Falling blocks | Classic in `Clickomania.html`, Falling blocks in `ClickomaniaTetris.html` |
| Fall speed | Slow, Normal, Fast | Normal |

Colors in order: red, silver, green, blue, orange, yellow, cyan, purple.

In falling blocks mode the top part of the board starts empty: about 40% of the rows, but at least 5, so there is always room for the first piece.

## Run it

Open `Clickomania.html` or `ClickomaniaTetris.html` in any modern browser. No server is needed.

```bash
git clone https://github.com/mohammadkad/Clickomania.git
cd Clickomania
# open Clickomania.html or ClickomaniaTetris.html in your browser, or serve the folder locally:
python3 -m http.server 8000
# then visit http://localhost:8000/Clickomania.html and http://localhost:8000/ClickomaniaTetris.html
```

### Host it on GitHub Pages

1. Push the files to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. There is no `index.html`, so the bare repository URL will not show a game. Open the games at these addresses:
   - `https://mohammadkad.github.io/Clickomania/Clickomania.html` (classic)
   - `https://mohammadkad.github.io/Clickomania/ClickomaniaTetris.html` (Tetris version)

## Project structure

```
Clickomania/
├── Clickomania.html         # classic Clickomania (falling blocks available as an option)
├── ClickomaniaTetris.html   # same game, falling blocks on by default
└── README.md
```

## How it works

The game state is a 2D array of color indexes, with `-1` for an empty cell.

- **Finding a group:** an iterative flood fill from the clicked cell over its four neighbors with the same color.
- **Gravity:** for each column, stones are compacted toward the bottom.
- **Column shift:** any column with an empty bottom cell is removed and the columns to its right move left.
- **Game over (classic):** the board is empty or no two neighboring cells share a color.
- **Undo / redo (classic):** each move pushes a copy of the board and score onto a stack.

Falling blocks mode adds:

- **Pieces:** the seven tetromino shapes are stored as cell offsets, each cell carrying its own color. Rotation turns the offsets 90° and tries small sideways kicks if the rotated piece does not fit.
- **Overlay:** the falling piece is drawn on a separate CSS grid on top of the board, so clicking stones is never interrupted by the piece moving.
- **Timer:** a `setInterval` tick moves the piece down one row. When it cannot move, its cells are written into the board and gravity is applied.
- **Spawn check:** on each tick without an active piece, the game looks for columns where the top four rows are free across the piece's width, and spawns the piece there. If none exist and there is no valid click, the game is over.
- **Clearing under a piece:** if clearing stones moves stones into the piece's cells, the piece is pushed up until it fits.

Customizing is easy:

- **Colors:** edit the `--c0` … `--c7` CSS variables at the top of the stylesheet.
- **Sizes:** edit the `SIZES` array in the script (`[name, columns, rows]`).
- **Scoring:** edit the `pts()` function and the bonus and penalty values in `play()`.
- **Pieces:** edit the `SHAPES` array (cell offsets `[row, column]`).
- **Default mode and speed:** change `falling` and `speed` in the state variables near the top of the script. This is the only difference between the two files.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari, on desktop or mobile. The games use CSS Grid, CSS custom properties and `localStorage` (the games still work if storage is blocked, but best scores are not saved).

## Roadmap ideas

- Sound effects
- Background picture revealed as stones are cleared
- Custom board size and color count
- Hint button
- Speed that increases over time in falling mode
- Single-color pieces option
- Online high scores

Contributions and issues are welcome.

## Credits

- **Author:** Mohammad Kadkhodaei
- **Version:** 1.0
- **Inspired by:** [Clickomania!](https://www.clickomania.ch/click/ClassicClick.html) by Matthias Schüssler

## License

Released under the [MIT License](https://opensource.org/licenses/MIT). Add a `LICENSE` file to the repository with your name and the year, or replace this section if you prefer a different license.
