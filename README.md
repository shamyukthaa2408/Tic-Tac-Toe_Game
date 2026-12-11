# Tic-Tac-Toe (Command Line)

A simple two-player Tic-Tac-Toe game for the terminal, written in Python. Players take turns entering a number from 1 to 9 to place their mark on the board.

## Features

- Two-player local game (Player 1 uses `X`, Player 2 uses `O`)
- Numbered board so players can choose squares 1 to 9
- Input validation for non-numeric entries and out-of-range numbers
- Automatic win detection across rows, columns, and diagonals

## Requirements

- Python 3.6 or newer

No external libraries are needed.

## How to Run

1. Save the file as `Tic_Tac_Toe_Game.py`.
2. Open a terminal in the folder containing the file.
3. Run:

   ```bash
   python Tic_Tac_Toe_Game.py
   ```

## How to Play

The board is labeled with numbers:

```
1 | 2 | 3
--+---+--
4 | 5 | 6
--+---+--
7 | 8 | 9
```

- Player 1 (`X`) goes first.
- On your turn, type the number of the square you want and press Enter.
- The first player to get three marks in a row, column, or diagonal wins.
- The game ends when a player wins and the final board is displayed.

## Code Overview

| Element | Purpose |
|---|---|
| `board` | A list of 9 strings representing the squares, initially `"1"` to `"9"` |
| `players` | Maps each symbol (`X`, `O`) to a player name |
| `winning_combinations` | The 8 index triples that form a win |
| `occupied` | A set of square indices that have been played |
| `display_board()` | Prints the current board |
| `check_winner(symbol)` | Returns `True` if the given symbol has a winning line |
| `make_move(symbol)` | Prompts the current player until they enter a valid move |

## Known Issues

- Occupied squares are not blocked. The check in `make_move` uses `position is occupied`, which compares the integer to the set object and is always `False`, so a player can overwrite an existing mark. It should be `position in occupied`.
- There is no draw detection. If all nine squares fill without a winner, the game keeps asking for input.

## Possible Improvements

- Add draw detection
- Let players play again after a game ends
- Add a computer opponent
- Track scores across multiple rounds

## License

Free to use and modify for learning purposes.
