## Virtual Cricket (Console)

Virtual Cricket is a simple, interactive console game written in C++. Build two teams from a pool of players, toss, and play two short innings. The game is turn-based and uses random outcomes per ball.

### Features

- Create two teams (`Team-A`, `Team-B`) by selecting 4 players each from a pool of 11.
- Toss to choose batting or bowling first.
- Each innings consists of 6 balls.
- Live score updates per ball and automatic result calculation.
- End-of-match summary with per-player batting/bowling stats.

### Gameplay Flow

1. View the player pool (11 players).
2. Select 4 players for `Team-A` (by index 0-10).
3. Select 4 players for `Team-B` (by index 0-10, without duplicates).
4. Toss: choose 1 to bat or 2 to bowl for the toss-winning team.
5. First innings (6 balls):
   - Press Enter to bowl each ball.
   - Choose the bowler by index from the bowling team.
   - Random outcomes per ball: 0 (OUT) or runs of 1, 2, 3, 4, or 6.
6. Second innings: teams swap roles and chase begins.
7. Match ends with winner/draw and full scorecards.

### Controls and Input

- Press Enter when prompted to proceed/bowl the next ball.
- Enter numeric indices (0-10) to pick players.
- Enter `1` to bat or `2` to bowl on the toss choice.

### Requirements

- C++ compiler supporting C++17.
- On Windows, MinGW-w64 (g++) is recommended.
- Note: the source includes `#include <bits/stdc++.h>`, which is GCC-specific. Use MinGW-w64 on Windows or any GCC/Clang toolchain that provides it.

### Build (Windows, PowerShell)

```powershell
# From the project folder
g++ -std=c++17 -O2 -pipe project.cpp -o project.exe
```

If you use MSVC (cl), `bits/stdc++.h` is not available. Prefer MinGW-w64, or replace the header with standard C++ headers before building with MSVC.

### Run

```powershell
./project.exe
```

### Screenshots

Welcome screen:
![Welcome](./welcome_page.png)

Player pool:
![All Players](./all_players.png)

Team selection:
![Create Teams](./create_teams.png)

Toss:
![Toss](./toss.png)

Bowler selection:
![Bowler Selection](./bowler%20selection.png)

Innings start:
![Innings Start](./innings_start.png)

Final result:
![Final Result](./final%20result.png)

### Repository Layout

- `project.cpp`: game source code
- `project.exe`: prebuilt Windows executable (if present)
- `project.o`: object file (if present)

### Notes

- Teams are fixed at 4 players each and 6 balls per innings (tunable in code via `playersPerTeam` and `maxBalls`).
- Player names are predefined in the code and can be edited in `Game::Game()`.
- Randomness uses `srand(time(NULL))`; outcomes vary each run.
- Scoring excludes 5; possible per-ball runs are 1, 2, 3, 4, or 6 (and 0 for OUT).

### License

No license specified. Add one if you intend to share or distribute.
