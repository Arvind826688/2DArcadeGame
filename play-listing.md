# Play Listing — Hands-on Scenarios

Guided, self-verifying scenarios for 2D Arcade Game. Each play: goal,
steps, expected outcome. **The desktop build is blocked on missing assets
(roadmap §1)** — Plays 1–4 are the post-restoration path; Play 5 is the
only currently runnable artifact.

## Play 1 — Build restoration check (post-roadmap§1)

- **Goal:** the configure error is gone.
- **Steps:** after assets land, `cmake -S . -B build && cmake --build
  build --config Release`.
- **Expected:** configure succeeds; CMake copies `assets/` + `config/`;
  `2DArcadeGame` launches to the title screen.
- **Covers:** [plan.md](plan.md) FR-15.

## Play 2 — Core loop (wave survival)

- **Goal:** gameplay mechanics end-to-end.
- **Steps:** start game → move (WASD/arrows) → shoot (space) → survive
  waves.
- **Expected:** spawn delay shrinks over time; HUD score/combo/wave/health
  update; ESC pauses (music pauses too); death → GameOver state with
  score + wave.

## Play 3 — Combo & boss

- **Goal:** scoring depth.
- **Steps:** kill 3 enemies within 2 s → observe multiplier ×1.25, ×1.5…
  up to ×5; survive to the boss wave.
- **Expected:** 3 s red "BOSS APPROACHING" banner; boss health bar;
  regular enemies cleared on boss entry; boss defeat grants big score.

## Play 4 — Settings + high score persistence

- **Goal:** save system.
- **Steps:** adjust master/music/sfx sliders → quit → relaunch → check
  `%APPDATA%\2DArcadeGame\settings.dat`; finish a game → enter name at
  GameOver.
- **Expected:** volumes restored; `highscores.dat` holds `name score wave`
  sorted desc, capped at MAX_HIGH_SCORES.

## Play 5 — Web demo (currently the only runnable thing)

- **Goal:** preview the feel without a build.
- **Steps:** open `demo.html` in any browser → arrows move → space shoots.
- **Expected:** a playable canvas mini-game with enemies, bullets, and
  particles (simplified; not the C++ product).
- **Note:** [spec-data.md](spec-data.md) §4.

## Play 6 — tuning single-source verification (post-roadmap§2)

- **Goal:** tuning.json actually does something.
- **Steps:** change `enemy.health` in tuning.json → rebuild/restart.
- **Expected (after the loader lands):** behavior changes; malformed JSON
  falls back to defaults. (Today it does nothing — [plan.md](plan.md) FR-16.)

## Play 7 — Contributor onboarding path

- **Goal:** clone → first meaningful change.
- **Steps:**
  1. Read [plan.md](plan.md) FR-15/16 first.
  2. Take a [roadmap.md](roadmap.md) §1 or §2 item.
  3. Follow [commits.md](commits.md); run the CI matrix once it exists
     ([spec-ci.md](spec-ci.md) §2).
- **Exit:** green clone-to-build on your branch.