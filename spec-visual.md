# Spec — Visual (spec-visual)

Presentation standards for the game and docs.

## 1. Visual contract (traced)

| Element | Spec |
|---|---|
| Window | 1280×720, title "2D Arcade Game", VSync on |
| Palette (`Config::Colors`) | player `#4FC3F7` (light blue), enemy `#EF5350` (red), projectile `#FFEB3B` (yellow), background `#1A1A2E` (dark blue), HUD text white, health `#66BB6A` (green) |
| Shapes | rectangles/particles (SFML primitives); web demo uses triangles/eyes |
| HUD | score (top-right), multiplier, wave (top-center), health bar |
| Overlays | pause text, boss warning (red 40px) |

## 2. Feedback visuals

| Event | Visual |
|---|---|
| Hit / kills | particle bursts (500-pool) |
| Boss entry | 3 s red "BOSS APPROACHING" banner |
| Pause | white "PAUSED\nPress ESC to Resume" |
| Shield | circle around player |

## 3. Web demo (demo.html)

Dark background, emerald player triangle, amber bullets, red enemies with
white eyes, particle effects — self-contained canvas CSS/JS.

## 4. Documentation standards

- Statuses exactly: **Implemented (traced)**, **Planned**, **Proposed**,
  **Out of scope** — the README "Available" claim is corrected to the
  honest "source complete, build broken" framing ([plan.md](plan.md)).
- Mermaid flowchart consistent with module layout.
- Naming: files `PascalCase` per class; docs kebab-case.

## 5. Badges (README header)

| Badge | Source |
|---|---|
| CI | none exists — omit until workflows pass |
| License | omit until LICENSE lands |
| C++ / SFML | static shields only |