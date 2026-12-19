# Spec — CI (spec-ci)

Current state: **none**. The plan.

## 1. Current state (verified)

- No `.github/workflows/` file; run history **empty**.
- No tests, no ctest wiring, no CMake presets.
- The build itself currently **cannot pass CI** (missing `assets/` → CMake
  configure failure) — CI comes after roadmap §1.

## 2. Planned pipeline (roadmap §3)

```yaml
triggers:  push → master, pull_request → master
jobs:
  build (matrix: ubuntu-latest, windows-latest [, macos-latest])
    - checkout
    - install SFML (apt: libsfml-dev / vcpkg on Windows)
    - cmake -S . -B build
    - cmake --build build --config Release
    - ctest --test-dir build          # once tests exist (roadmap §4)
```

Smoke-test option (trace-based): boot the game to TitleState offscreen with
a virtual display (`xvfb-run` on Linux) and assert it opens a window —
cheap and catches loop/state init regressions.

## 3. Gate design

| Gate | Catches |
|---|---|
| CMake configure | missing dirs (the current assets bug) |
| Build (Release) | compile/link/warnings-as-errors option |
| ctest | Math/SaveManager/GameLoop unit tests (roadmap §4) |
| Demo check (optional) | demo.html stays servable |

## 4. What's missing (honest)

| Gap | Plan |
|---|---|
| No CI at all | roadmap §3 — gated on §1 build restoration |
| No tests | roadmap §4 (Catch2 + ctest) |
| No Dependabot config | add `dependabot.yml` with CI |

## 5. Hygiene rules

1. CI lands only after the assets fix — otherwise every run is red
   forever.
2. Docs-only pushes keep CI green.
3. CMake/source changes must pass the matrix.