# 2D Arcade Game

An endless survival 2D top-down shooter built with C++17 and SFML 2.5.

**Status:** Available (local CMake + vcpkg build)

## Key Capabilities

- **State Machine Architecture**: `TitleState`, `PlayingState`, `SettingsState`, `HighScoreState`, and `GameOverState` managed by `Game` and `GameLoop`.
- **Entities & Combat**: `Player`, `Enemy`, `Boss`, `Projectile`, and `PowerUp` entities with `CollisionSystem` and `SpawnSystem`.
- **Audio & Visual Feedback**: `ParticleSystem`, `Camera`, `HUD`, and `AudioManager`.
- **Persistence & Tuning**: `SaveManager` for high-score persistence and `config/tuning.json` for gameplay balancing.
- **Interactive Preview**: Includes `demo.html` in the repository root.

## Architecture

```mermaid
flowchart TD
    Main["main.cpp"] --> Game["Game / GameLoop"]
    Game --> States["GameState (Title / Playing / Settings / HighScore / GameOver)"]
    States --> Systems["Systems (Input, Spawn, Collision)"]
    States --> Entities["Entities (Player, Enemy, Boss, Projectile, PowerUp)"]
    States --> FX["ParticleSystem, Camera, HUD, AudioManager"]
    States --> Save["SaveManager & config/tuning.json"]
```

## Quick Start

### Prerequisites
- C++17 compiler (Visual Studio 2022 / GCC / Clang)
- CMake 3.16+
- SFML 2.5+ (e.g., via `vcpkg install sfml:x64-windows`)

### Build
```powershell
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build . --config Release
```

## Tech Stack
- C++17, CMake 3.16+, SFML 2.5 (`system`, `window`, `graphics`, `audio`), JSON config (`config/tuning.json`).

## License
No license file is currently present in this repository.