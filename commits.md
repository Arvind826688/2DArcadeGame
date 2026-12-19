# Commits — Convention & History

Commit conventions plus the verified development history grounding
[changelog.md](changelog.md).

## 1. Convention

Conventional Commits style: `type: imperative summary` (lowercase, no
trailing period, ≤72 chars). Types: `feat`, `fix`, `test`, `ci`, `docs`,
`chore`, `build`, `perf`. Asset additions use `feat(assets)`/`docs(assets)`.

## 2. Remote-first workflow note

Changes land via the GitHub Contents API (file-by-file commits). **Default
branch: `master`** — pushes and any future CI must target `master`.

## 3. Verified history

### v1.0.0 — initial implementation (as committed, 2026-12-18)
- Game shell (`main`, `Game`, `GameLoop`, `Camera`, `Config`); five states
  (Title/Playing/Settings/HighScore/GameOver); entities (Player, Enemy,
  Boss, Projectile, PowerUp) with AI/phase logic; systems (Input, Spawn,
  Collision); effects (500-pool particles); HUD; AudioManager (volumes,
  pause/resume); SaveManager (highscores.dat + settings.dat);
  config/tuning.json (unused mirror); demo.html web preview;
  CMakeLists (3.16, C++17, SFML 2.5, /W4 or -Wall -Wextra -Wpedantic).
- Community files: CONTRIBUTING, SECURITY, bug-report template, PR template.

### Documentation restoration (2026-12-19)
`docs:` batch adding the 22-file documentation system with README
cross-links. The README's "Available" claim was corrected to the honest
"source complete, build broken (assets missing)" state.

## 4. Lessons encoded

1. **"Available" is a claim the build must back** — the missing `assets/`
   makes the README's availability statement false at configure time; the
   status was corrected and the gap promoted to roadmap §1.
2. **Never document config that isn't wired** — tuning.json's "balancing"
   role was disproven by grep; the docs now state Config.h is canonical.
3. **Fallback paths can be Windows-only** — the arial.ttf fallback hides
   the missing-font problem on Windows and crashes silently elsewhere;
   roadmap §5.
4. **A web demo is a preview, not a port** — demo.html is documented as a
   simplified canvas mini-game, not the C++ product.

## 5. Pending maintainer decisions (recorded, not acted on)

- LICENSE selection — commits.md §5 (MIT suggested to match the org).
- tuning.json loader vs. removal.
- Asset licenses/attribution for the assets/ restoration.
- Web demo hosting (Pages candidate).

## 6. Documentation commits

Docs land as `docs:` commits. Docs-only batches must not touch `src/`,
`CMakeLists.txt`, or `config/`; the (future) CI matrix is the no-regression
guard once it lands ([spec-ci.md](spec-ci.md) §2).