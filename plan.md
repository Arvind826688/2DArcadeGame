# 2D Arcade Game — Project Plan

**2D Arcade Game** — an endless survival 2D top-down shooter built with
C++17 and SFML 2.5.

> **Status: Incomplete as committed.** The source tree is complete and
> coherent, but the **`assets/` directory (audio + fonts) is absent from the
> repository** — CMake fails at configure (`file(COPY .../assets ...)`
> targets a missing directory), and the game's runtime asset loads
> (`assets/audio/game_music.ogg`, `assets/fonts/arcade.ttf`) cannot succeed;
> only the Windows font fallback (`C:/Windows/Fonts/arial.ttf`) would work.
> The README's "Available" status is therefore corrected here.
> [roadmap.md](roadmap.md) §1 restores the build.

---

## 1. Objectives

1. **Endless survival shooter**: waves of enemies escalate in intensity via
   a tuned spawn curve; the player survives as long as possible.
2. **Arcade feel**: fixed-timestep simulation, combo multiplier scoring,
   hit-stop, boss waves with warnings, power-ups.
3. **Complete game shell**: title, settings (audio sliders), high scores,
   game-over flows, persistence.

## 2. Scope

### In scope
- State-machine architecture (Title / Playing / Settings / HighScore /
  GameOver) driven by `Game` + `GameLoop`.
- Entities: Player (movement, shield, invulnerability, firing),
  Enemy (AI behaviors), Boss (phases, health bar, warning), Projectile,
  PowerUp.
- Systems: Input, Spawn (scaling), Collision (AABB).
- Effects: 500-particle system; Camera (follow/lerp); HUD (score, combo
  multiplier, wave, health).
- Audio: music loop + SFX with master/music/sfx volume, pause/resume.
- Persistence: high scores + settings in `%APPDATA%\2DArcadeGame\`
  (Windows) or `./` (fallback).
- Packaging: CMake 3.16+, C++17, SFML 2.5; vcpkg toolchain documented.
- Interactive web demo: `demo.html` (simplified JS canvas version).

### Out of scope (explicitly)
- **The missing `assets/`** — a restoration task, not a feature
  ([roadmap.md](roadmap.md) §1).
- Online multiplayer / leaderboards.
- Controller/gamepad support (keyboard only, traced).
- Level design beyond procedural wave spawning.

## 3. Architecture (as implemented)

```mermaid
flowchart TD
    Main["main.cpp"] --> Game["Game / GameLoop"]
    Game --> States["GameState (Title / Playing / Settings / HighScore / GameOver)"]
    States --> Systems["Systems (Input, Spawn, Collision)"]
    States --> Entities["Entities (Player, Enemy, Boss, Projectile, PowerUp)"]
    States --> FX["ParticleSystem, Camera, HUD, AudioManager"]
    States --> Save["SaveManager & config/tuning.json"]
```

## 4. Requirements (traceable)

| # | Requirement | Status | Evidence |
|---|---|---|---|
| FR-1 | Fixed-timestep loop (60 Hz) with accumulator + anti-spiral clamp | Implemented (traced) | `GameLoop.cpp` |
| FR-2 | 5-state machine with transitions | Implemented (traced) | `states/*` |
| FR-3 | Player movement (accel/friction/clamp), firing, invulnerability, shield | Implemented (traced) | `Player.cpp` |
| FR-4 | Combo multiplier scoring (0.25 inc, 5 max, 2 s timeout) | Implemented (traced) | `Player.cpp::addScore` |
| FR-5 | Enemy AI (chase, flank, slow, kamikaze behaviors) | Implemented (traced) | `Enemy.cpp` |
| FR-6 | Boss with phases, warning, health bar, clears enemies | Implemented (traced) | `Boss.cpp`, `PlayingState::spawnBoss` |
| FR-7 | Spawn system with wave scaling (delay 2.0→0.3 s) | Implemented (traced) | `SpawnSystem.cpp` |
| FR-8 | AABB collision system | Implemented (traced) | `CollisionSystem.cpp` |
| FR-9 | Particle effects (500) | Implemented (traced) | `ParticleSystem.cpp` |
| FR-10 | Camera follow | Implemented (traced) | `Camera.cpp` |
| FR-11 | HUD (score/combo/wave/health) | Implemented (traced) | `HUD.cpp` |
| FR-12 | Audio manager (music+SFX, volumes, pause/resume) | Implemented (traced) | `AudioManager.cpp` |
| FR-13 | Settings sliders persisted (settings.dat) | Implemented (traced) | `SettingsState.cpp`, `SaveManager.cpp` |
| FR-14 | High-score persistence (highscores.dat, name+score+wave) | Implemented (traced) | `SaveManager.cpp` |
| FR-15 | **Build completes with assets** | **Broken** — `assets/` missing | CMake configure fails |
| FR-16 | **tuning.json actually tunes gameplay** | **Not wired** — Config.h constants only | no JSON reader anywhere |
| FR-17 | CI | **Missing** | no `.github/workflows` |

## 5. Milestones

| Milestone | Status |
|---|---|
| M1 — Game shell + fixed-timestep loop | Implemented (traced) |
| M2 — Entity systems (play/enemy/boss/projectile/powerup) | Implemented (traced) |
| M3 — Systems (input/spawn/collision) + effects/camera/HUD | Implemented (traced) |
| M4 — Audio + save persistence | Implemented (traced) |
| M5 — **Build restored (assets committed)** | **Planned** — [roadmap.md](roadmap.md) §1 |
| M6 — **Web demo parity** | Implemented (demo.html exists; simplified) |
| M7 — CI | **Planned** — [roadmap.md](roadmap.md) §3 |

## 6. Risks & mitigations

| Risk | Mitigation |
|---|---|
| Build broken by missing assets (the #1 issue) | roadmap §1 — commit generated placeholder-free assets (CC0 audio/fonts) with attribution |
| Gameplay tuning duplication (Config.h vs tuning.json) | roadmap §2 — wire a JSON loader or remove the file; single source of truth |
| No CI → nothing verifies the build | roadmap §3 — linux/macOS/windows matrix build |
| No LICENSE | roadmap §4 — owner decision (MIT suggested to match the org) |
| Windows-only font fallback path | roadmap §1 — ship arcade.ttf with attribution (offline option) |