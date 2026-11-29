# The Last Train (CS-1002 Programming Fundamentals, Semester Project)

**Team:** Ammar Shabbir (26I-2555), Rayyan Mustafa (26I-2581)

The Last Train is a deterministic, text-based rescue game written in C++ without classes. The player explores a 5-floor building with 20 rooms, collects items and clue digits, unlocks the security cabinet with the code 427 to get the Train Key, repairs Lift 2, and boards the train before Energy or Time runs out.

## Requirements
- g++ with C++17 support (MinGW on Windows, or g++ on Linux/macOS)

## Build
Run from the project root (the folder that contains `include`, `src`, and `data`):

```
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
```
The build produces no warnings.

## Run
```
.\last_train        (Windows PowerShell)
./last_train        (Linux / macOS)
```
Always run from the project root, because the game reads `data/building.txt` and writes into `out/`. The player starts in F1-R1. At launch, `validateStartingRoom()` checks that the train platform F5-R2 is reachable from the start room.

## Commands
| Command | What it does |
|---|---|
| `move <floor> <room>` | move to a connected room (floors 1-5, rooms 1-4) |
| `inspect` | search the room (reveals clue digits) |
| `collect <symbol>` | pick up an item in the room |
| `use <symbol>` | use an item from your inventory |
| `unlock <code>` | enter the cabinet code in F5-R1 |
| `map` | show the building |
| `obj` | show the objectives checklist |
| `save` / `load` | save or load `out/savegame.txt` |
| `quit` | end the game and write the summary |

## Project structure
```
include/    9 header files (config, state, level, simulator, physics, switches, logger, util, viewer_iface)
src/core/   8 source files (main_core, level, simulator, physics, switches, logger, util, viewer_iface_core)
data/       building.txt (map), initial-state.txt (start values), test_input.txt and test_win.txt (command scripts)
out/        savegame.txt, game_summary.txt, and the run1/run2 determinism outputs
docs/       Project_Diagram.jpg, Flowchart.png, ConsoleUI.png
```

## Files
- **Reads:** `data/building.txt` (ASCII map) and `data/initial-state.txt` (start values).
- **Writes:** `out/savegame.txt` (on `save`) and `out/game_summary.txt` (when the game ends). The summary contains the result, final score, remaining Energy and Time, the completed-objectives checklist, and an audit line.

## Verifying determinism
The same commands must always give the same output. The game uses no random numbers and no clock. From the project root in PowerShell:
```
Get-Content data\test_win.txt | .\last_train | Out-File -Encoding ascii out\run1.txt
Get-Content data\test_win.txt | .\last_train | Out-File -Encoding ascii out\run2.txt
fc.exe out\run1.txt out\run2.txt
```
`fc.exe` reports: **no differences encountered**.

`data/test_win.txt` plays a complete winning route (35 commands) and ends with `Result: VICTORY` and `Final Score: 220/520`. `data/test_input.txt` is a short smoke test. The committed files in `out/` come from the winning run.

## Design notes and assumptions
- **Numbering:** the player sees floors 1-5 and rooms 1-4. Inside the arrays, indexes are 0-based. The conversion (`-1`) happens where the handlers call the physics functions.
- **Invalid actions** are rejected before any change, so they cost no Energy or Time.
- **Resource limits:** Energy starts and caps at 100, Time starts and caps at 50.
- **Lift 1** connects rooms R2 and R3 on Floor 1 with rooms R2 and R3 on Floor 2. Without this, the building would split into two unreachable halves.
- **Energy Packs:** F1-R4 has two packs, but the map has one symbol, so the second is added when the map loads. Energy Packs, the Emergency Toolkit, and the Observation Token take effect as soon as they are collected and cost no Energy or Time.
- **Boarding the train:** use the Train Key (`use ^`) in F5-R2. This gives +100 and ends the mission as a victory. The project description does not list prerequisites for boarding, so the Full Mission Victory bonus (+100) is awarded only if the passenger was rescued and the cat secured as well. By our route analysis, doing both within the starting Time (50, plus 15 from the Observation Token) is practically out of reach under the given costs, so a winning run normally scores 220. The code still awards the bonus if it is achieved.
- **Start room:** `validateStartingRoom()` runs a reachability search (flood fill) over all 20 rooms. It ignores locks and items and only checks that F5-R2 can be reached.
- **Memory safety:** the project uses only fixed-size arrays with bounds checks and `nullptr` checks. There is no `new` or `delete`, so there are no memory leaks.

## Release
Tag: `v1.0.26I-2555`