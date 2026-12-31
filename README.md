# Connect 4

The classic two-player game in the Windows console, written in C++. Players type their names, take turns picking a column, and the token falls into place with a short animation. First to line up four wins.

```
  1   2   3   4   5   6   7
+---+---+---+---+---+---+---+
| - | - | - | - | - | - | - |
+---+---+---+---+---+---+---+
| - | - | - | - | - | - | - |
+---+---+---+---+---+---+---+
| - | - | - | - | - | - | - |
+---+---+---+---+---+---+---+
| - | - | - | - | - | - | - |
+---+---+---+---+---+---+---+
| - | X | O | - | - | - | - |
+---+---+---+---+---+---+---+
| X | O | X | O | - | - | - |
+---+---+---+---+---+---+---+
```

## What it does

- Two players on one keyboard, each with their own name
- Tokens drop down the column with a small animation
- Stops you from playing into a full column
- Checks for four in a row horizontally, vertically and on both diagonals

## How the code is laid out

Everything is in `Connect4/Connect4.cpp`, around 160 lines, built around one `Connect4` struct:

- `initialize` sets up an empty 6 by 7 board
- `displayBoard` draws the grid
- `makeMove` checks the column and places the token
- `simulateDrop` animates the fall
- `checkWinner` scans the board after each move

## Running it

The easiest way is Visual Studio: open `Connect4.sln` and press F5.

With g++ on Windows (MinGW):

```bash
g++ Connect4/Connect4.cpp -o connect4
connect4
```

It includes `windows.h`, so to build on macOS or Linux, delete that line first.

## What I'd add

- Declare a draw when the board fills up with no winner (right now the game doesn't notice)
- A computer opponent using minimax
