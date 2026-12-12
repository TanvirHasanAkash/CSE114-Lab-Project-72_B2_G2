<div align="center">

# Lab Project (72_B2 Group-2)

Solution to the lab project for DIU CSE114 Fall-2026 Course.

<a href="https://daffodilvarsity.edu.bd/">
	<img src="https://img.shields.io/static/v1?label=University&message=Daffodil%20International%20University&color=005A9C&style=flat-square" alt="University" />
</a>
<img src="https://img.shields.io/static/v1?label=Course&message=CSE114%20Programming%20and%20Problem%20Solving%20Lab&color=0288D1&style=flat-square" alt="Course" />
<br />
<img src="https://img.shields.io/static/v1?label=Course%20Teacher&message=Mir%20Safwan%20Marzouq%20%28MSM%29&color=ED6C02&style=flat-square" alt="Course Teacher" />
<img src="https://img.shields.io/static/v1?label=Project%20Name&message=Tic-Tac-Toe&color=D32F2F&style=flat-square" alt="Project Name" />
<img src="https://img.shields.io/static/v1?label=Section&message=72_B2&color=7B1FA2&style=flat-square" alt="Section" />
<img src="https://img.shields.io/static/v1?label=Credit&message=1.5&color=2E7D32&style=flat-square" alt="Credit" />
<br />
<img src="https://img.shields.io/static/v1?label=Standard&message=C23&color=00599C&style=flat-square" alt="C23" />
<img src="https://img.shields.io/static/v1?label=License&message=Unlicense&color=607D8B&style=flat-square" alt="License" />

</div>

---

## Table of Contents

- [Group Members](#group-members)
- [Project Structure](#project-structure)
- [Building and Running](#building-and-running)
- [How to Play](#how-to-play)
- [Group Lab Project Details](#group-lab-project-details)
- [License](#license)

---

## Group Members

The members of this group lab project are:

| SL | Name | Student ID |
| :---: | :--- | :---: |
| 01 | Md. Tanvir Hasan Akash | `262-15-167` |
| 02 | Mohammad Mahin Rahman | `262-15-297` |
| 03 | Kalvi Gajakhor Uttsha | `262-15-159` |
| 04 | Irani Akter (Beiman) | `262-15-195` |
| 05 | Humayra Tabassum | `262-15-318` |

---

## Project Structure

```text
.
├── src/
│   └── main.c            # Complete Tic-Tac-Toe game logic, board renderer, and UI
├── CMakeLists.txt        # C23 CMake configuration with strict warnings & release flags
├── CMakePresets.json     # Ninja-based debug and release build presets
├── LICENSE               # The Unlicense (Public Domain)
└── README.MD             # Project documentation
```

---

## Building and Running

### With CMake

#### Debug
Configure and build (Debug):

```sh
cmake --preset debug
cmake --build --preset debug
```

Run the debug build (Windows):
```bat
.\build\debug\TicTacToe.exe
```

Run the debug build (Linux / macOS):
```sh
./build/debug/TicTacToe
```

#### Release
Configure and build (Release):
```sh
cmake --preset release
cmake --build --preset release
```

Run the game (Windows):
```bat
.\build\release\TicTacToe.exe
```

Run the game (Linux / macOS):
```sh
./build/release/TicTacToe
```

### Build Directly Without CMake

```sh
gcc -std=c23 -Wall -Wextra -Wpedantic -Werror -Wshadow src/main.c -o TicTacToe
./TicTacToe
```

---

## How to Play

1. Launch the program and enter **Player-1** and **Player-2** names when prompted.
2. Players take turns entering a 2-character board coordinate in **`<Column><Row>`** format:
   - **Column**: `A`, `B`, or `C` (case-insensitive: `a`–`c` also works)
   - **Row**: `1`, `2`, or `3`
   - **Examples**: `A1`, `b2`, `C3`
3. After each match ends in a win or draw, the current scores are displayed and you are asked `Want to rematch? (Y/N)`.
   - Enter `Y` (or `y`) to reset the board and start another round with the starting player swapped.
   - Enter `N` (or `n`) to view the final **Game Summary** and exit.

### Sample Board Preview

```text
It's Player 1's (X) turn!
 @     |  A  |     |  B  |     |  C  |    
    *  -  -  -  -  -  -  -  -  -  -  -  * 
 -  |  X     X  |           |           | 
 1  |     X     |           |           | 
 -  |  X     X  |           |           | 
    |  -  -  -  -  -  -  -  -  -  -  -  | 
 -  |           |     O     |           | 
 2  |           |  O     O  |           | 
 -  |           |     O     |           | 
    |  -  -  -  -  -  -  -  -  -  -  -  | 
 -  |           |           |           | 
 3  |           |           |           | 
 -  |           |           |           | 
    *  -  -  -  -  -  -  -  -  -  -  -  * 
> C1
```

---

## Group Lab Project Details

### Objective

Develop a simple two-player Tic-Tac-Toe game using C programming. The application should allow two users to play against each other in multiple rounds, track individual player wins, and offer rematches after each game.

### Requirements

1. Use a 2D array (3×3) to represent the game board.
2. Functionalities:
   - Implement a function to display the current game board clearly using characters like X and O.
   - Implement a function to allow players to make a move by selecting a row and column.
   - Validate input to ensure it's within range and the selected cell is empty.
   - Alternate turns between Player-1 (X) and Player-2 (O).
   - Implement a function to check for a winner (three identical symbols in a row, column, or diagonal).
   - Implement a function to detect a draw when all cells are filled and no winner is found.
   - Keep count of how many times each player has won.
   - After each game, offer a rematch option:
     - If the players agree, reset the board and continue.
     - If they decline, display the final win counts and end the program.

### Guidelines

- Ensure proper input validation and user-friendly prompts.
- Maintain game state in a loop to support multiple matches until players choose to exit.
- Use modular code with separate functions for game logic, board display, input handling, and win checking.
- Keep the interface simple, text-based, and intuitive for smooth gameplay.

### Deliverables

- Source code files
- A brief report explaining:
  - The game logic and structure,
  - How player turns and winning conditions are handled,
  - How the rematch system and win tracking are implemented.

---

## License

This project is released into the public domain under [The Unlicense](LICENSE).
