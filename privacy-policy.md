# Privacy Policy

**Effective date:** 2026-12-19 · **Project:** 2D Arcade Game · **Maintainer:**
Arvind826688 (UnnatSystems)

## 1. Scope

This policy covers the 2D Arcade Game **software** (source, binaries, docs)
and its **repository** on GitHub.

## 2. The short version

The game is **fully local**: it renders, plays audio, and writes two small
text files (high scores, audio settings) under `%APPDATA%\2DArcadeGame\`
on Windows or the working directory elsewhere. **No network communication,
no accounts, no telemetry, no ads** — ever.

## 3. Data the software processes (all local)

| Data | Where | Lifetime |
|---|---|---|
| High scores (name, score, wave) | `%APPDATA%\2DArcadeGame\highscores.dat` | until you delete the file |
| Audio settings (3 floats) | same dir, `settings.dat` | same |
| Nothing else | — | — |

**What it does NOT do:** no analytics, no crash reporting, no auto-update,
no cloud saves, no web requests. The `demo.html` preview runs entirely in
your browser and sends nothing (no server code at all).

## 4. Your rights

- You are the controller and processor of the above data: inspect the two
  text files, edit them, or delete them at any time — the game treats
  missing files as fresh defaults.
- Repository data (commits/issues you authored) is handled via GitHub's
  processes — open an issue and the maintainer will assist.
- The project performs no processing of personal data on behalf of its
  users ([research-log.md](research-log.md) R4).

## 5. Children

General-audience game; nothing is collected from anyone.

## 6. Changes

Material changes land as commits to this file with a new effective date and
a [changelog.md](changelog.md) note. Any feature adding networking,
accounts, or telemetry (all out of scope — [plan.md](plan.md) §2) requires
a plan revision, an ADR, and a fresh review of this policy first.

## 7. Contact

Open an issue at https://github.com/Arvind826688/2DArcadeGame/issues.