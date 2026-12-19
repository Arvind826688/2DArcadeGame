# Spec — Backend Services & Interfaces (spec-backend)

Modules, CMake, packaging.

## 1. Project layout

```
CMakeLists.txt          # project(2DArcadeGame VERSION 1.0.0), C++17
src/
  main.cpp
  core/     Game, GameLoop, Camera, Config
  states/   Title, Playing, Settings, HighScore, GameOver (+ GameState base)
  entities/ Entity, Player, Enemy, Boss, Projectile, PowerUp
  systems/  InputSystem, SpawnSystem, CollisionSystem
  effects/  ParticleSystem
  audio/    AudioManager
  save/     SaveManager
  ui/       HUD
  utils/    Math
config/tuning.json      # (unconsumed mirror — roadmap §2)
demo.html               # web mini-game preview
docs/…                  # (n/a in repo; this 22-file system adds guides)
```

## 2. CMake contract

| Aspect | Value |
|---|---|
| min version | 3.16 |
| standard | C++17 (required) |
| SFML | `find_package(SFML 2.5 COMPONENTS system window graphics audio REQUIRED)` |
| warnings | MSVC `/W4`; else `-Wall -Wextra -Wpedantic` |
| asset copies | `file(COPY assets config DESTINATION build)` — **fails without assets/** |
| include dirs | `src` (private) |

## 3. Interfaces (public headers)

- `GameState`: `init/update/render/handleEvent/shouldChangeState/…`
- `Entity`: `update/render/isActive/getBounds/…`
- `SaveManager::getInstance()` — singleton; `saveSettings/loadSettings`,
  `addHighScore/saveHighScores/loadHighScores`
- `AudioManager::getInstance()` — `playMusic/playSound/pause/resume/volume*`
- `Config` namespace: constexpr constants + `Colors`

## 4. Persistence interface (SaveManager)

- `getSavePath()`: `%APPDATA%\2DArcadeGame\` (Windows SHGetFolderPath) / `./`
- text line format `name score waveReached` (istringstream), sorted desc,
  capped `MAX_HIGH_SCORES`
- settings: three floats written line-by-line

## 5. Build & packaging

| Command | Purpose |
|---|---|
| `cmake ..` + `cmake --build .` | default build (configure blocked until assets) |
| vcpkg toolchain | documented 3rd-party SFML install path |

## 6. Configuration surface

| Knob | Mechanism |
|---|---|
| gameplay/feel | `Config.h` constants (canonical) |
| visual | `Config::Colors` |
| audio | settings.dat via SettingsState |
| future JSON tuning | roadmap §2 (loader decision) |

## 7. Observability

No logging framework; stdout/stderr only; runtime asset failures degrade
silently (font fallback) — a flagged gap ([spec-errors.md](spec-errors.md) §6).

## 8. Dependencies

SFML 2.5 (system/window/graphics/audio) — vcpkg or system package; no other
runtime deps. No CI wiring exists yet ([spec-ci.md](spec-ci.md)).