# Security (security.md)

Threat model for 2D Arcade Game — a **local desktop game** with no network,
no accounts, and local save files.

*(This restored file coexists with the pre-existing `SECURITY.md` policy,
which remains authoritative for the disclosure process.)*

## 1. Security stance (plain statement)

The game renders SFML graphics, plays local audio, and reads/writes text
save files under `%APPDATA%\2DArcadeGame\` (Windows) or `./`. There is no
networking, no subprocesses, no elevation. The surface is minimal.

## 2. Threat model (STRIDE-lite)

| Threat | Vector | Status |
|---|---|---|
| Spoofing | n/a (no identity) | n/a |
| Tampering | hand-edited highscores.dat/settings.dat | **Bounded** — value-only text (name/score/wave/volumes); parse failures skipped to defaults; no code execution path |
| Repudiation | no audit trail | **Accepted** (local game) |
| Information disclosure | save file contents (player name, scores) | **Accepted** — user-owned text files; no exfiltration path |
| DoS | crafted huge save file | **Bounded** — line-capped reads (`MAX_HIGH_SCORES`), floats parsed from streams |
| Elevation | none | n/a — no privileged APIs |

## 3. Implemented controls (traced)

| Control | Where |
|---|---|
| No network APIs anywhere | codebase audit: zero socket/curl |
| Save resilience | malformed lines skipped; missing files → defaults |
| Path hygiene | fixed `%APPDATA%\2DArcadeGame\` basename; no user-controlled paths |
| Font fallback | Windows-only, hardcoded system path (flagged in roadmap §5) |
| C++ warnings | `/W4` / `-Wall -Wextra -Wpedantic` at build |

## 4. Dependency & supply chain

Single dependency: SFML 2.5 (system/window/graphics/audio) via vcpkg or
system package. No transitive network-capable deps at runtime. Future
bundled assets (roadmap §1) must carry licenses (CC0/SIL-OFL) with
attribution.

## 5. Reporting

Personal educational project — no bounty/SLA. Open an issue at
https://github.com/Arvind826688/2DArcadeGame/issues. The pre-existing
SECURITY.md covers the disclosure-process stance.