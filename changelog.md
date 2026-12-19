# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] — build restoration planned

Documented in [roadmap.md](roadmap.md) §1–3; **no code changed** during the
documentation restoration. Summary:

- Commit a real `assets/` directory (audio + fonts) so the CMake configure
  and runtime asset loads succeed.
- Make gameplay tuning single-source (tuning.json is currently unused).
- Add CI + a test harness.

## [1.0.0] — as committed (2026-12-18)

### Added (source, traced)
- **Game shell**: `main.cpp`, `Game` (window, event, fixed-timestep drive),
  `GameLoop` (60 Hz accumulator, delta clamp `FIXED_TIMESTEP ×
  MAX_UPDATES_PER_FRAME`, anti-spiral), `Camera` (follow view).
- **States**: Title, Playing (waves, boss warnings, pause w/ ESC, hit-stop),
  Settings (master/music/sfx sliders), HighScore (entry + table),
  GameOver (score/wave/restart).
- **Entities**: `Player` (accel/friction, clamp, shield, invulnerability,
  fire rate, combo multiplier 0.25→5× , power-up effects),
  `Enemy` (chase/flank/kamikaze/slow behaviors), `Boss` (spawn warning,
  phases, health bar, enemy clear), `Projectile` (player + enemy),
  `PowerUp`.
- **Systems**: `InputSystem`, `SpawnSystem` (initial delay 2 s → min
  0.3 s, per-second decrease), `CollisionSystem` (AABB).
- **Effects/UI**: `ParticleSystem` (500 particles), `HUD` (score, combo,
  wave, health bar).
- **Audio**: `AudioManager` (music loop + SFX slots; master/music/sfx
  volume clamping; pause/resume).
- **Persistence**: `SaveManager` — `highscores.dat` (name score waveReached,
  sorted desc, capped) + `settings.dat` in `%APPDATA%\2DArcadeGame\`
  (Windows) or `./` fallback; `MAX_HIGH_SCORES` cap.
- **Config**: `Config.h` constants (window, tuning values, colors);
  `config/tuning.json` (mirror — **not consumed at runtime**, planned
  wiring).
- **Web demo**: `demo.html` — a self-contained JS canvas mini-game
  (movement, shooting, enemies, particles, score) as an interactive preview.
- **Build**: CMake 3.16+ / C++17, SFML 2.5 components
  (system/window/graphics/audio), MSVC `/W4` or `-Wall -Wextra -Wpedantic`,
  vcpkg-based workflow documented.
- Community files: CONTRIBUTING, SECURITY, bug-report template, PR template.

### Known gaps (documented, not yet addressed)
- **`assets/` is missing** — the CMake configure step and runtime asset
  loads cannot succeed as committed.
- `tuning.json` is not wired to the game.
- No CI; no tests; no LICENSE.

[1.0.0]: https://github.com/Arvind826688/2DArcadeGame/releases/tag/v1.0.0