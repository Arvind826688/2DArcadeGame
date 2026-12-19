# Roadmap

Future work for **2D Arcade Game**, strictly within the declared scope: an
endless survival top-down shooter (C++17 + SFML 2.5). The first block
**restores the build** — the single most important gap; everything else
assumes a green build.

Legend: 🔎 researched (see [research-log.md](research-log.md)) · 🧪 test strategy known · 📄 spec exists

## Next (v1.1.0) — build restoration

### 1. Commit a real `assets/` directory 🧪
`src` references `assets/audio/game_music.ogg`, `assets/audio/sfx`
(pause etc.), and `assets/fonts/arcade.ttf`, but no `assets/` exists:
CMake `file(COPY ${CMAKE_SOURCE_DIR}/assets …)` fails at configure. Add
license-clean assets (CC0/SIL-OFL font with attribution) and verify
`cmake .. && cmake --build .` on Windows + Linux.
- Tests: every referenced asset resolves; a `-Wmissing-$asset` runtime log.

### 2. Make tuning real — one source of truth 🧪
`config/tuning.json` duplicates `Config.h` but **nothing reads it**.
Choose: (a) implement a small JSON config loader applied at startup
(keep tuning.json canonical), or (b) delete the file and keep compile-time
constants. Either way remove the README's "tuning for balancing" claim
until it's true ([plan.md](plan.md) FR-16).
- Tests: config round-trip; malformed-JSON fallback to defaults.

### 3. CI build matrix 🧪
No workflow exists. Add CI: CMake configure + build + `ctest`
(trace-based smoke: game boots to title state offscreen — SFML works with
a virtual display on Linux runners).
- Windows (vcpkg or find_package SFML), Ubuntu, macOS where feasible.

## Then (v1.2.0) — quality gate

### 4. Test harness 🧪
Pure-logic units first: `Math.h` helpers (normalize/clamp/moveTowards/lerp),
`SaveManager` high-score parse/sort/limit, `GameLoop` accumulator
(step-count invariants), spawn-curve math. Catch2 + ctest wired into CI.

### 5. Asset-loading resilience 📄
Replace the `C:/Windows/Fonts/arial.ttf` hardcoded fallback with a bundled
default; log missing assets clearly (currently silent failures degrade the
game with no message).

### 6. `demo.html` parity note 📄
The committed web demo is a simplified JS canvas mini-game (movement +
shooting + enemies + particles) — a marketing/screenshot-free visual, not
a port. Keep it in sync with the C++ game's feel; do not present it as the
desktop game.

## Later (v1.3.0) — polish within scope

### 7. Gamepad support (optional) 🧪
SFML Joystick API — keyboard-first remains the default.

### 8. Gameplay depth 📄
New power-up types, enemy elite variants, boss phase 2 (traced design
points in `Boss.cpp`).

## Explicitly out of scope (do not add without a plan revision)

Online multiplayer · save-cloud · level editor · engine rewrite (no ECS
migration) · monetization.

## Release checklist (every version)

1. CMake configure + build green on at least one runner (CI once §3 lands).
2. [changelog.md](changelog.md) updated (Keep a Changelog).
3. Version bumped in `CMakeLists.txt` (project VERSION) + saved-data format
   notes.
4. [commits.md](commits.md) convention respected; docs cross-links intact.