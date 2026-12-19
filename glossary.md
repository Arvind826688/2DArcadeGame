# Glossary

Terms as used in this project's documentation.

## Engine

**Fixed timestep** — simulation updates at 60 Hz (`FIXED_TIMESTEP = 1/60`)
regardless of render rate.

**Accumulator** — the time-bank that converts render delta into whole
simulation steps (`GameLoop`).

**Anti-spiral (of death)** — clamping delta to `timestep × maxUpdates` so a
slow frame can't cascade into runaway catch-up.

**State machine** — the five `GameState`s (Title/Playing/Settings/
HighScore/GameOver) plus `Game`/`GameLoop` orchestration.

**Hit-stop** — brief freeze on impactful events (`m_hitStopTimer`).

## Entities & combat

**Player** — accelerational movement, shield circle, invulnerability
window, firing.

**Enemy** — 4 AI flavors (chase/flank/slow/kamikaze) with contact damage.

**Boss** — wave-spawned boss with 3 s warning, health bar, enemy clear.

**Projectile / PowerUp** — shots (player+enemy) and pickups (speed/fire
rate multipliers).

**Combo multiplier** — 0.25 increments up to ×5 within a 2 s window.

**Wave scaling** — spawn delay shrinks 2.0 → 0.3 s over time.

**AABB** — axis-aligned bounding-box collision.

## Systems

**SpawnSystem** — edge spawning + `MAX_ENEMIES` cap.

**CollisionSystem** — AABB pairs with invulnerability gating.

**InputSystem** — keyboard mapping (WASD/arrows, space, ESC).

**ParticleSystem** — 500-particle pool for explosions/deaths.

**Camera** — centered follow view with lerp and world clamping.

**HUD** — score, multiplier, wave, health bar.

## Persistence & config

**SaveManager** — singleton; `highscores.dat` (name score wave) and
`settings.dat` (master/music/sfx) under `%APPDATA%\2DArcadeGame\` (or `./`).

**Config.h** — the actual tuning constants (constexpr).

**tuning.json** — unused mirror of Config.h (planned wiring, roadmap §2).

## Assets

**assets/** — the missing directory (audio + arcade.ttf) that blocks the
build (roadmap §1).

**SFX** — named sound slots ("pause" etc.) via `AudioManager::playSound`.

## Demo & process

**demo.html** — self-contained JS canvas mini-game preview (browser).

**vcpkg** — package manager for SFML (documented toolchain flow).

**Traced** — verified in source during restoration.

**CI** — none exists yet ([spec-ci.md](spec-ci.md)).

**ADR** — architecture decision record ([decisions.md](decisions.md)).