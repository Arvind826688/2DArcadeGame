# Decisions (Architecture Decision Records)

Significant decisions with lasting consequences, newest last. Format:
context → decision → consequences → status. Verified against the code before
recording.

---

## ADR-AG-1: Fixed-timestep simulation loop

- **Status:** Accepted (initial design; reaffirmed)
- **Context:** Typical SFML games update per-frame with `dt`; that couples
  simulation to display rate.
- **Decision:** Fixed 60 Hz steps fed by an accumulator with delta clamping
  and a per-frame step cap (`GameLoop.cpp`).
- **Consequences:** (+) Deterministic physics/gameplay; anti-spiral.
  (−) Interpolation is not implemented — rendering jumps between fixed
  steps (acceptable at 60 Hz).
- **Related:** [spec-engine.md](spec-engine.md) §1.

## ADR-AG-2: State-machine game shell

- **Status:** Accepted (initial design)
- **Context:** Five distinct screens with distinct input/update/render.
- **Decision:** `Game`/`GameLoop` drive a `GameState` protocol; each screen
  is a state.
- **Consequences:** (+) Clear transitions, isolated screens; (−) state
  bloat risk if screens multiply (bounded today).

## ADR-AG-3: Compile-time tuning constants first (tuning.json later) — status correction

- **Status:** Accepted (initial) — **with a correction in this docs pass**
- **Context:** `config/tuning.json` exists and the README claims it "tunes
  gameplay"; **no code reads it** — `Config.h` constexpr constants are the
  real tuning source.
- **Decision:** Keep Config.h canonical; wire or delete tuning.json
  ([roadmap.md](roadmap.md) §2) — the README claim was corrected.
- **Consequences:** (+) Constants are compile-time checked; (−) duplication
  risk stays until §2 lands.

## ADR-AG-4: Keyboard-first input (no gamepad)

- **Status:** Accepted (initial design)
- **Context:** Arcade pedigree could imply gamepad-first.
- **Decision:** Keyboard (WASD/arrows/space/ESC) is the only input surface.
- **Consequences:** (+) Simple `InputSystem`; (−) gamepad support is a
  roadmap §7 optional.

## ADR-AG-5: Build-blocking asset policy (PROPOSED)

- **Status:** Proposed (2026-12-19, documentation pass)
- **Context:** Assets are referenced but absent — the build fails.
- **Proposal:** Commit license-clean assets (CC0 audio, SIL-OFL font with
  attribution) and make CMake degrade gracefully (warn, not fail) if
  `assets/` is absent, keeping a bundled default font
  ([roadmap.md](roadmap.md) §1 and §5).
- **Consequences:** (+) Build restored; (−) binary assets in git (small
  here: audio a few hundred KB).
- **Decision needed from:** repo owner on asset licenses. No action in this
  docs pass.

## ADR-AG-6: English-only, no resources

- **Status:** Accepted (2026-12-19, documentation pass)
- **Context:** SFML has no resource system; arcade font coverage is Latin
  only.
- **Decision:** English-only; keep new strings grouped for future
  extraction ([spec-i18n.md](spec-i18n.md) §4).
- **Consequences:** (+) No plumbing; (−) localization later is a MINOR with
  a font set.