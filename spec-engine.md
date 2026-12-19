# Spec — Engine (spec-engine)

The game engine: loop, states, entities, systems, effects.

## 1. Game loop (`GameLoop`, `Game`)

- Fixed timestep `FIXED_TIMESTEP = 1/60`.
- `accumulateAndGetUpdateCount(maxUpdates)`: delta clamp
  (`min(delta, timestep × maxUpdates)`), accumulator, loop updates,
  safety cap resets accumulator (anti-spiral of death).
- `Config::MAX_UPDATES_PER_FRAME = 5`.
- `Game` drives states: `update`, `handleEvent`, `render`; VSync enabled.

## 2. State machine

| State | Role |
|---|---|
| TitleState | start, controls hint |
| PlayingState | wave/boss orchestration, pause (ESC + audio pause/resume), hit-stop, boss warning (3 s), enemy clearing on boss spawn |
| SettingsState | master/music/sfx sliders (0–100 clamped), live audio apply, persistence via SaveManager |
| HighScoreState | name entry + sorted table (desc, capped) |
| GameOverState | score/wave display, restart/menu |

Transition per `GameState` protocol (init/update/render/handleEvent +
change-state).

## 3. Entities

| Entity | Behaviors (traced) |
|---|---|
| Player | speed multiplier effects, accel 1500 / friction 800, screen clamp, shield visual, invulnerability 1.5s, fireRate 0.15s, velocity-based movement (`moveTowards`) |
| Enemy | chase, flank (perpendicular), slow (0.5×), kamikaze (0.3× speed, 0.8× on…) — `Enemy.cpp` variants; contactDamage 15 |
| Boss | spawns top-center, warning timer, health bar (width-scaled), despawns/clears normal enemies on entry; phase logic in `Boss.cpp` |
| Projectile | speed 600, size 8, lifetime 2s, out-of-bounds cull (±50 margin), player + enemy sets |
| PowerUp | pickup effects (speed/fire-rate multiplier — `Player` fields) |

## 4. Systems

| System | Contract |
|---|---|
| InputSystem | keyboard state mapping (WASD/arrows/space/ESC) |
| SpawnSystem | delay starts 2.0 s, decreases 0.02/s to min 0.3 s; `MAX_ENEMIES` cap; spawns at edges |
| CollisionSystem | AABB; player↔enemy (invulnerability gate), projectile↔enemy, enemy↔player, powerup↔player |

## 5. Effects & presentation

| Module | Detail |
|---|---|
| ParticleSystem | 500-particle pool, spawn on events (death/explosions) |
| Camera | view centered on player, lerp follow, clamps to world |
| HUD | score, combo multiplier (x N), wave text, health bar |

## 6. Audio (`AudioManager`)

- Music loop (`playMusic(path, loop)`), SFX (`playSound(name, vol, pitch)`),
  per-slot active sounds; `setMasterVolume`/`setMusicVolume`/`setSFXVolume`
  clamped 0–100; pause/resume music.
- Loads from `assets/audio/…` — blocked by missing assets today.

## 7. Scoring

`SCORE_PER_KILL = 100` × combo multiplier (increments 0.25 → max 5.0,
2 s timeout); high-score entry records name + score + waveReached.

## 8. Complexity & limits

| Path | Note |
|---|---|
| update loop | O(entities) per fixed step, capped 5/frame |
| collision | O(n·m) AABB pairs (bounded by MAX_ENEMIES=50, MAX_PROJECTILES=100) |
| assets | blocked until roadmap §1 |