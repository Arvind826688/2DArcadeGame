# Spec — Data (spec-data)

Persistence, configuration, and asset data.

## 1. Save files (`SaveManager`)

| File | Content | Format |
|---|---|---|
| `highscores.dat` | name score waveReached per line | space-separated text; capped at `MAX_HIGH_SCORES`; sorted desc by score |
| `settings.dat` | masterVolume musicVolume sfxVolume | 3 floats (traced parse: master then music then sfx) |

Location: `%APPDATA%\2DArcadeGame\` on Windows via
`SHGetFolderPathA(CSIDL_APPDATA)`; **`./` fallback** on other platforms.
Directory created on save (`CreateDirectoryA`).

## 2. Configuration data (the honest split)

| Source | Consumption |
|---|---|
| `src/core/Config.h` (constexpr) | ✅ **the actual tuning** — window, player, projectile, enemy, spawner, scoring, colors |
| `config/tuning.json` | ❌ **not read by any code** — mirrors Config.h values; wired in roadmap §2 |

Known risks documented: duplicated values already drift (e.g. JSON
`"fireRate": 0.15` matches, but there is no enforcement); roadmap chooses
loader-vs-removal.

## 3. Asset data (the gap)

| Asset | Referenced by | Present? |
|---|---|---|
| `assets/audio/game_music.ogg` | `PlayingState::init` (loop) | ❌ missing |
| `assets/audio/sfx/*` (e.g. "pause") | `AudioManager::playSound` | ❌ missing |
| `assets/fonts/arcade.ttf` | `PlayingState` (+ other states) | ❌ missing |
| fallback `C:/Windows/Fonts/arial.ttf` | font fallback path | Windows-only |

CMake `file(COPY ${CMAKE_SOURCE_DIR}/assets …)` requires the directory —
the current configure failure ([plan.md](plan.md) FR-15).

## 4. Web demo data (`demo.html`)

A self-contained HTML file (10.8 KB): JS canvas mini-game with Player
(triangle), Bullets, Enemies (with eyes), Particles, score — playable
offline; simplified, not a port of the C++ game.

## 5. Data lifecycle

```
first run → defaults (Config.h) → saves created on change
high-score entry → sorted, capped, persisted
settings change → sliders → SaveManager::saveSettings
assets → (roadmap §1) shipped in repo, copied by CMake
```