# CCS Chess

A desktop chess game built in Java with [libGDX](https://libgdx.com/) as a collaborative university team project at Misamis University.

> `[Screenshot placeholder: add a screenshot or short GIF of the chessboard and map selector here]`

## Features

- **Full desktop chess gameplay:** Complete board state management, turn flow, and legal move validation.
- **Three themed maps:** Classic, Ancient City, and Sakura.
- **Three computer opponent levels:**
  - **Easy:** random legal move with capture bias
  - **Medium:** depth-2 minimax search
  - **Hard:** alpha-beta minimax search
- **Window & fullscreen controls:** Press **F11** to toggle fullscreen while remembering your previous window size.

## My role

I served as **team lead and coordinator** for this project:

- Designed and implemented the core **`game_logic`** layer (chess rules, board state, turn flow, and move validation).
- Coordinated task division across the team and **integrated** teammates' UI screens, art assets, and AI bot modules into the working game.

## Team credits

- **Ronniel Tianga ([@zoval](https://github.com/zoval)):** Team lead, coordinator, core game logic, and integration
- `[Teammate Name (@github-handle)]`: UI screens and visual assets
- `[Teammate Name (@github-handle)]`: AI bots (`ai_networking`)
- `[Teammate Name (@github-handle)]`: Backend / sound / QA

## Project structure

Most day-to-day code lives under `core/src/main/java/io/github/ccs`:

| Package | Responsibility |
| --- | --- |
| `game_logic` | Chess rules, board state, turn flow, and move validation |
| `ui` | Screens, HUDs, menus, themes, and input-facing UI code |
| `ai_networking` | Computer opponent logic (Easy, Medium, Hard bots); networking is planned |
| `backend` | Persistence, settings, and save/load support |
| `sound` | Music, sound effects, and playback settings |
| `core/src/test/java/io/github/ccs/qa` | Automated checks and QA helpers |

`lwjgl3` holds the desktop launcher (`MainGame` wires startup across shared modules).

## How to run

Requires a JDK compatible with Gradle and LWJGL3.

```powershell
# Windows
.\gradlew.bat lwjgl3:run

# macOS / Linux
./gradlew lwjgl3:run
```

To build a runnable desktop JAR (output in `lwjgl3/build/libs`):

```powershell
.\gradlew.bat lwjgl3:jar
```

<details>
<summary>Gradle task reference</summary>

- `--continue`: keep running remaining tasks even if one fails
- `--daemon`: reuse the Gradle daemon for faster repeated builds
- `--offline`: use cached dependencies only
- `--refresh-dependencies`: re-verify dependency snapshots
- `build`: build sources and archives across all modules
- `clean`: remove `build` output folders
- `test`: run automated tests (prefix with `core:` to target a module, e.g. `core:test`)

</details>
