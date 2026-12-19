# README — 2D Arcade Game

An endless survival 2D top-down shooter built with C++17 and SFML 2.5.

**Status:** ⚠️ **Source complete, build broken as committed** — the
`assets/` directory (audio + fonts) is missing from the repository, so the
CMake configure step (`file(COPY .../assets ...)`) fails. The build
restoration is the top roadmap item ([roadmap.md](roadmap.md) §1); the game
loop, states, entities, and systems are implemented and traced
([plan.md](plan.md) §4).

## Key Capabilities

- **State Machine Architecture**: `TitleState`, `PlayingState`,
  `SettingsState`, `HighScoreState`, and `GameOverState` managed by `Game`
  and `GameLoop` (fixed 60 Hz timestep with accumulator + anti-spiral
  clamp).
- **Entities & Combat**: `Player` (combo multiplier scoring, shield,
  invulnerability), `Enemy` (4 AI behaviors), `Boss` (phases + warning),
  `Projectile`, `PowerUp`, with `CollisionSystem` + `SpawnSystem` (wave
  scaling).
- **Audio & Visual Feedback**: `ParticleSystem` (500), `Camera`,
  `HUD` (score/combo/wave/health), `AudioManager` (music + SFX, three
  volume channels).
- **Persistence & Settings**: `SaveManager` for high scores + settings in
  `%APPDATA%\2DArcadeGame\` (Windows) or `./`; `config/tuning.json`
  (⚠️ mirrored constants — not loaded at runtime, see [plan.md](plan.md)
  FR-16).
- **Interactive Preview**: `demo.html` — a simplified JS canvas mini-game
  playable in any browser (not a port of the C++ game).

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

### Build (requires roadmap §1 first — assets missing)
```powershell
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build . --config Release
```

### Play in your browser
Open `demo.html` directly — arrow keys to move, space to shoot.

## Documentation

| Document | Purpose |
|---|---|
| [plan.md](plan.md) | Objectives, scope, honest status table |
| [roadmap.md](roadmap.md) | Build restoration + hardening plan |
| [changelog.md](changelog.md) | Version history (Keep a Changelog) |
| [spec-engine.md](spec-engine.md) | Game loop, entities, systems |
| [spec-backend.md](spec-backend.md) | Modules, CMake, vcpkg |
| [spec-data.md](spec-data.md) | Saves, config, assets |
| [spec-ux.md](spec-ux.md) | Game feel & UX |
| [spec-delivery.md](spec-delivery.md) | Packaging & release |
| [spec-ci.md](spec-ci.md) | CI plan |
| [spec-errors.md](spec-errors.md) | Error handling |
| [spec-i18n.md](spec-i18n.md) | Localization posture |
| [spec-visual.md](spec-visual.md) | Visual standards |
| [spec-start.md](spec-start.md) | Getting-started guide |
| [security.md](security.md) | Threat model (local game) |
| [privacy-policy.md](privacy-policy.md) | Data handling |
| [terms-of-service.md](terms-of-service.md) | Usage terms |
| [research-log.md](research-log.md) | Research sources & findings |
| [glossary.md](glossary.md) | Terminology |
| [decisions.md](decisions.md) | Architecture decision records |
| [commits.md](commits.md) | Commit conventions & history |
| [play-listing.md](play-listing.md) | Hands-on scenarios |

## Tech Stack
- C++17, CMake 3.16+, SFML 2.5 (`system`, `window`, `graphics`, `audio`).

## License
No license file is currently present in this repository — a maintainer
decision is tracked in [commits.md](commits.md) §5.