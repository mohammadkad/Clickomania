# Clickomania!

A single-page, zero-dependency Clickomania (also known as SameGame or Chain Shot) puzzle game written in pure HTML, CSS and JavaScript. It is styled after the classic Windows XP program: a blue title bar, a beige icon toolbar and a black grid of flat, colored tiles.

> Inspired by the original **Clickomania!** by Matthias Schüssler: <https://www.clickomania.ch/click/ClassicClick.html>
>
> This is an independent fan re-implementation. It is not affiliated with or endorsed by the original author, and it contains no code or assets from the original program.

## Features

- Single file, no build step, no libraries, no network requests
- Classic Clickomania rules with score, undo and redo
- 3 to 8 colors (default: 5)
- 5 board sizes (default: 10 × 17)
- Hover preview of the group you are about to remove, with its size and points
- Best score saved per color count and board size (in `localStorage`)
- Responsive: the board scales to fit desktop and mobile screens
- Keyboard accessible, with labeled tiles for screen readers
- Light and dark desktop background that follows the system setting

## How to play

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

## Toolbar

| Button | Action |
| --- | --- |
| ▦ | New game (new random board) |
| ⟲ | Restart the current board from the beginning |
| ↶ | Undo (unlimited) |
| ↷ | Redo |
| ⚙ | Options: number of colors and board size, then starts a new game |
| ! | Statistics: score, stones left, best score |
| ? | How to play |
| *i* | About |

### Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Move between stones and buttons |
| `Enter` / `Space` | Click the focused stone or button |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Y` | Redo |
| `Esc` | Close the open dialog |

## Options

| Option | Values | Default |
| --- | --- | --- |
| Colors | 3, 4, 5, 6, 7, 8 | 5 |
| Board size | Small 8 × 12, Default 10 × 17, Wide 15 × 10, Large 15 × 20, Huge 20 × 25 | Default 10 × 17 |

Colors in order: red, silver, green, blue, orange, yellow, cyan, purple.

## Run it

Save the game as `index.html` and open it in any modern browser. No server is needed.

```bash
git clone https://github.com/mohammadkad/Clickomania.git
cd Clickomania
# open index.html in your browser, or serve it locally:
python3 -m http.server 8000   # then visit http://localhost:8000
```

### Host it on GitHub Pages

1. Push `index.html` to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The game will be available at `https://mohammadkad.github.io/Clickomania/`.

## Project structure

```
Clickomania/
├── index.html   # the whole game: markup, styles and script
└── README.md
```

## How it works

The game state is a 2D array of color indexes, with `-1` for an empty cell.

- **Finding a group:** an iterative flood fill from the clicked cell over its four neighbors with the same color.
- **Gravity:** for each column, stones are compacted toward the bottom.
- **Column shift:** any column with an empty bottom cell is removed and the columns to its right move left.
- **Game over:** the game ends when the board is empty or no two neighboring cells share a color.
- **Undo / redo:** each move pushes a copy of the board and score onto a stack.

Customizing is easy:

- **Colors:** edit the `--c0` … `--c7` CSS variables at the top of the stylesheet.
- **Sizes:** edit the `SIZES` array in the script (`[name, columns, rows]`).
- **Scoring:** edit the `pts()` function and the bonus and penalty values in `play()`.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari, on desktop or mobile. The game uses CSS Grid, CSS custom properties and `localStorage` (the game still works if storage is blocked, but best scores are not saved).

## Roadmap ideas

- Sound effects
- Background picture revealed as stones are cleared
- Custom board size and color count
- Hint button
- Online high scores

Contributions and issues are welcome.

## Credits

- **Author:** Mohammad Kadkhodaei
- **Version:** 1.0
- **Inspired by:** [Clickomania!](https://www.clickomania.ch/click/ClassicClick.html) by Matthias Schüssler

## License

Released under the [MIT License](https://opensource.org/licenses/MIT). Add a `LICENSE` file to the repository with your name and the year, or replace this section if you prefer a different license.
