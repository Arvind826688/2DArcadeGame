# Spec — Getting Started (spec-start)

Zero to a build (honestly: blocked until assets land), then contributing.

## 1. Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Compiler | C++17 (VS2022 / GCC / Clang) | warnings enforced (`/W4` or `-Wall -Wextra -Wpedantic`) |
| CMake | 3.16+ | `cmake_minimum_required(VERSION 3.16)` |
| SFML | 2.5+ | components: system window graphics audio |
| Package mgr (optional) | vcpkg | documented toolchain flow |

## 2. The honest build status

**The repo does not build as committed**: `CMakeLists.txt` copies
`${CMAKE_SOURCE_DIR}/assets` into the build dir, and `assets/` is absent —
the configure step errors. Additionally the runtime expects
`assets/audio/game_music.ogg`, SFX files, and `assets/fonts/arcade.ttf`
(falls back to `C:/Windows/Fonts/arial.ttf` on Windows only).

**Until [roadmap.md](roadmap.md) §1 lands, the only runnable artifact is
`demo.html`** — open it in a browser (arrows move, space shoots).

## 3. When assets exist — build flow

```powershell
mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build . --config Release
```

CMake copies `assets/` and `config/` into the build tree. Run
`2DArcadeGame.exe` (or from the build dir on Linux/macOS).

## 4. Game controls (traced)

| Action | Key |
|---|---|
| Move | WASD / arrows (accel + friction) |
| Shoot | Space |
| Pause / resume | ESC |
| Menu navigation | keyboard (states are keyboard-first) |

## 5. Save locations

| File | Location |
|---|---|
| highscores.dat | `%APPDATA%\2DArcadeGame\` (Windows) or `./` |
| settings.dat | same |

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| CMake configure fails on `file(COPY .../assets)` | assets missing | roadmap §1 |
| No music/sound | `assets/audio/*.ogg` absent | roadmap §1 |
| Missing font glyphs / crash on font | arcade.ttf absent; Windows-only arial fallback | roadmap §1 |
| Game behavior/limits differ from README table | tuning.json unused — Config.h rules | roadmap §2 |

## 7. Contributor quick-path

1. Read [plan.md](plan.md) FR-15/16 (the two honest gaps).
2. Take a [roadmap.md](roadmap.md) §1 item — assets with attribution or the
   tuning single-source fix.
3. Follow [commits.md](commits.md); run the CI matrix once it exists
   ([spec-ci.md](spec-ci.md) §2).