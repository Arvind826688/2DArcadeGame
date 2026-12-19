# Spec — i18n (spec-i18n)

Localization posture for the arcade game.

## 1. Current state (and why)

- **UI language:** English only (inline string literals in states/HUD).
- **No resource extraction** — no locale system; SFML renders text via
  fonts (arcade.ttf lacks broad glyph coverage; fallback arial only in
  Windows).

## 2. What is already locale-safe

| Aspect | State |
|---|---|
| Numeric formats | score/wave via std::to_string (invariant) |
| Save formats | locale-independent text streams |
| Audio/sfx | asset-keyed, not locale-dependent |
| Web demo | English strings inline (static HTML) |

## 3. Boundaries (documented, accepted)

- Arcade font glyph coverage limits non-Latin text — localization would
  need a second font (roadmap §1 asset set includes arcade.ttf only).
- No RTL.

## 4. Rules for contributors

1. New UI strings: keep in states' literal pool, grouped near the top of
   each file for future extraction.
2. No locale-sensitive `sprintf`/stream formatting for scores/durations
   (use integer/`std::to_string`).
3. Fonts: prefer fonts with Latin + future non-Latin coverage from the
   start (SIL-OFL candidates in roadmap §1).

## 5. Revisit triggers

Open an ADR before localizing if distribution outside English-speaking
audiences is planned. Estimated shape: a string table + font set — a MINOR
([spec-delivery.md](spec-delivery.md) §6).