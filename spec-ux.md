# Spec — UX (spec-ux)

The arcade experience.

## 1. Product shape

Keyboard-first endless survival shooter: WASD/arrows + space, ESC pause;
five screens (title/playing/settings/high-score/game-over); immediate
arcade feedback (hit-stop, particles, combo multiplier, boss warnings).

## 2. Screens

| Screen | Content |
|---|---|
| Title | game title, "press to start", controls hint |
| Playing | HUD (score/combo/wave/health), player, enemies, boss warning banner, pause overlay |
| Settings | three volume sliders (live apply), back |
| HighScore | name entry prompt + sorted table (10 max) |
| GameOver | score, wave reached, restart/menu prompt |

## 3. Interaction rules (traced)

| Rule | Detail |
|---|---|
| Pause | ESC toggles; music pauses/resumes; "PAUSED" overlay |
| Boss warning | 3 s red banner before boss entry |
| Hit-stop | frozen-frame effect on select events (m_hitStopTimer) |
| Combo | kills within 2 s raise multiplier ×0.25 → ×5 |
| Spawn ramp | delay 2.0 → 0.3 s over time (endless escalation) |

## 4. UX principles

1. **Immediate feedback** — particles/combo/pause feedback on every event.
2. **Clearly readable HUD** — score/multiplier/wave/health at fixed
   positions; multiplier text prominent.
3. **Safe persistence** — settings/high-scores survive restarts; save dir
   created automatically.
4. **Keyboard-first** — no mouse dependency (traced input surface).

## 5. UX anti-goals (scope)

No mouse/controller requirement, no settings beyond audio, no
localization, no in-game tutorial beyond the title hint. Scope in
[plan.md](plan.md) §2.