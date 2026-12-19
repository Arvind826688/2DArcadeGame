# Spec — Errors (spec-errors)

Error handling across the game.

## 1. Error taxonomy

| Layer | Kind | Mechanism |
|---|---|---|
| Window | SFML window creation failure | `Game` ctor — propagates; app cannot start (no graceful path traced) |
| Assets | missing font | fallback `C:/Windows/Fonts/arial.ttf` (Windows only) |
| Assets | missing audio | `playMusic`/`playSound` fail silently — no load-error surfacing (gap) |
| CMake | missing assets dir | **configure fails** — the current state (roadmap §1) |
| Saves | missing/corrupt files | treated as empty defaults (highscores/settings loaders) |
| Saves | parse errors in a line | malformed lines skipped (`if (iss >> …)`) |
| Collision/update | degenerate states | null-guards on entity pointers (`if (!enemy)` checks traced) |

## 2. Failure-degradation ladder

| Failure | Degradation |
|---|---|
| Fonts missing | arial fallback (Windows) → mis-rendered text (other OS) |
| Audio missing | silent game; gameplay unaffected (design: audio is cosmetic) |
| Saves corrupt | defaults + fresh files on save |
| Boss/enemy spawn edge cases | spawn guards (`enemy == nullptr`, bounds) |

## 3. Silent-failure trade-off (documented)

Audio/font asset failures are silent — no log line, no user message. That
is acceptable for a toy arcade build **only while assets are the known
blocker**; roadmap §1 (assets) + §5 (asset-loading resilience with a log)
close it.

## 4. Save-file resilience (traced)

- `loadHighScores`: missing file → empty; malformed lines skipped; sort
  desc; capped.
- `loadSettings`: missing file → defaults; three floats parsed in order;
  garbage line tolerated (stream state).
- Save dir auto-created (`CreateDirectoryA`) on Windows.

## 5. Known gaps (documented, roadmap)

| Gap | Path |
|---|---|
| No crash log / error reporting | roadmap §4 test harness + §5 logging |
| Font fallback is Windows-only | roadmap §5 bundled default font |
| CMake configure fails (assets) | roadmap §1 — the umbrella gap |
| No exit-code contract | n/a (desktop game) |

## 6. Message change policy

User-visible strings are in the states (POSIX/UTF-8 literals); no resource
extraction (English-only, [spec-i18n.md](spec-i18n.md)). Tests pin
behavior, not strings.