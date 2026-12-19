# Research Log

Sources consulted and findings applied during the documentation restoration
(2026-12-19). Format: what was researched → what was learned → where it
landed.

## R1 — Repo-state facts (verified, not assumed)

**Sources:**
- The repository API: tree (~50 files), metadata (`license: null`, default
  branch `master`), run history (**empty** — no workflow file).

**Findings applied:**
- **The defining finding:** the README claims "Available (local CMake +
  vcpkg build)" but **no `assets/` directory exists**. CMakeLists executes
  `file(COPY ${CMAKE_SOURCE_DIR}/assets …)` — configure fails. Runtime
  references `assets/audio/game_music.ogg`, SFX files, and
  `assets/fonts/arcade.ttf` (fallback: Windows-only arial).
  Corrected the status to "source complete, build broken"
  ([plan.md](plan.md) FR-15, [spec-start.md](spec-start.md) §2).
- **`config/tuning.json` is never loaded** (grep for `tuning|ifstream` in
  `src/` shows only SaveManager's `.dat` reads) — README's "gameplay
  balancing" claim is misleading; all tuning is `Config.h` constexpr
  ([plan.md](plan.md) FR-16, [spec-data.md](spec-data.md) §2).
- `demo.html` is a genuine self-contained JS canvas mini-game (movement,
  bullets, enemies, particles) — documented as a simplified preview, not a
  port ([spec-data.md](spec-data.md) §4).

## R2 — SFML game architecture standards

**Sources:**
- SFML game-loop best practice: fixed-timestep with accumulator + clamped
  delta (the "Fix Your Timestep" pattern) — implemented here in
  `GameLoop.cpp` (traced, verified).
- State-machine architecture for SFML games (title/playing/settings/highscore/gameover) — matches the repo's design.

**Findings applied:**
- The loop's `accumulateAndGetUpdateCount` matches the canonical pattern
  (delta clamp = anti-spiral; safety cap) — documented as the engine's
  correctness core ([spec-engine.md](spec-engine.md) §1).
- The state-machine split is the standard SFML organization; the docs
  describe the five states per the source.

## R3 — CMake/vcpkg workflows

**Sources:**
- CMake find_package + `file(COPY)` asset bundling conventions; vcpkg
  toolchain usage documented in the repo README.

**Findings applied:**
- Documented the CMake contract (3.16, C++17, SFML components, warning
  flags, asset copies) in [spec-backend.md](spec-backend.md) §2.
- The assets gap is precisely a CMake configure failure — roadmap §1
  restores it with license-clean assets (CC0 audio, SIL-OFL font).

## R4 — OSS/GDPR framing for a local game

**Sources:**
- [TermsFeed – Will GDPR affect open-source projects?](https://www.termsfeed.com/blog/gdpr-open-source/)
- [GDPR.eu – privacy notice guidelines](https://gdpr.eu/privacy-notice/)

**Findings applied:**
- Zero-network local game → user is controller/processor; the privacy
  policy documents the two text files and the browser-only demo
  ([privacy-policy.md](privacy-policy.md) §2–3).

## Accuracy checks performed during restoration

- Grep-verified that no code reads `tuning.json` before calling the
  "tuning not wired" findings.
- Tree-verified that `assets/` is absent (and CMakeLists references it)
  before flagging the build as broken.
- Read `GameLoop.cpp`, `SaveManager.cpp`, `PlayingState.cpp` (init/spawn/
  pause), `Config.h`, `SpawnSystem.cpp`, and the demo HTML before
  documenting behavior.
- Handled the `SECURITY.md`/`security.md` case-collision as in prior
  repos (upstream kept aside, cross-referenced).

## Open questions raised (tracked, not decided)

1. LICENSE selection — commits.md §5 (MIT suggested to match the org).
2. tuning.json: implement loader vs. delete (roadmap §2).
3. Web demo: keep as preview / host on Pages (delivery §7).