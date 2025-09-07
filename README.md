# Chess

![bandicam-2020-08-26-16-04-02-240](https://user-images.githubusercontent.com/54972727/91351484-61da9300-e7b6-11ea-8f8b-c3b24cb9d484.gif)

# Chess Game

![bandicam-2020-08-26-16-04-02-240](https://user-images.githubusercontent.com/54972727/91351484-61da9300-e7b6-11ea-8f8b-c3b24cb9d484.gif)

## Overview

Chess is an interactive chess solitaire game that allows you to set up chess pieces, start a game, and execute moves according to defined rules. The game uses a command interface where you can set up pieces and control game flow using commands such as:
- `setup_chess`: Place a chess piece on the board.
- `start_game`: Begin the game after setting up.
- `move_and_capture`: Execute moves that include capturing opponent pieces.
- `moves`: Display all possible moves for a selected piece (including invalid moves to help with debugging).
- `reset_game`, `undo`, and `redo`: Manage game state and allow for corrections.

## Features

- **Interactive Chess Setup:**  
  Use the `setup_chess` command to add pieces to the board with proper validations for valid positions.
  
- **Game Commands:**  
  Start the game with `start_game`, then use `move_and_capture` to play moves and capture pieces.
  
- **Move Analysis:**  
  The `moves` command displays all potential moves for any chess piece, aiding in understanding rules and blockages.
  
- **Undo/Redo Functionality:**  
  Easily correct moves using the built-in `undo` and `redo` commands, making it a flexible environment to experiment with different strategies.
  
- **Error Handling:**  
  Multiple error cases (such as invalid slots, already-occupied positions, and illegal moves) are robustly handled to guide the user.

## How to Use

1. **Setup the Board:**  
   Use commands like:
   - `setup_chess(K,1,1)` to place a King at position (1,1).
   - `setup_chess(P,4,4)` to place a Pawn at position (4,4).

2. **Start the Game:**  
   Once the board is set up, use:
   - `start_game`  
     to begin the game.

3. **Execute Moves:**  
   To move or capture pieces, use:
   - `move_and_capture(2,3,1,4)`  
     This command moves a piece from position (2,3) to (1,4).

4. **View Possible Moves:**  
   To display available moves for a piece, use:
   - `moves(1,2)`

5. **Manage Game State:**  
   Use `reset_game` to start over, or `undo`/`redo` to revert or reapply moves.

## Command Reference

The available commands are defined in the system's event file and include:
- **setup_chess(c: CHESS; row: INTEGER; col: INTEGER)**  
  Sets up a chess piece on the board.
- **start_game**  
  Transitions the game state to "in progress".
- **move_and_capture(r1: INTEGER; c1: INTEGER; r2: INTEGER; c2: INTEGER)**  
  Handles piece movement and captures.
- **moves(row: INTEGER; col: INTEGER)**  
  Displays potential moves for the piece located at the given slot.
- **reset_game, undo, redo**  
  For managing and adjusting the current game state.

