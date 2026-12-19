# Spec — Delivery (spec-delivery)

Build, distribution, release process.

## 1. Packaging shape

| Aspect | Value |
|---|---|
| Type | desktop game (C++17 / SFML) |
| Build | CMake + compiler (Windows/Linux/macOS-capable) |
| Assets | `assets/` + `config/` copied into build tree (⚠️ assets missing) |
| Version | `project(2DArcadeGame VERSION 1.0.0)` |
| Distribution | source repo; no installers/packages exist |

## 2. Build recipes

```powershell
mkdir build; cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build . --config Release
```

## 3. Release process (checklist — proposed to start)

1. Build restored (roadmap §1) + CI green (roadmap §3).
2. [changelog.md](changelog.md) updated; version bumped in CMakeLists.
3. Tag `vX.Y.Z`; attach platform binaries (built per-OS) to the release.
4. Verify assets ship with binaries (CMake copy).
5. Docs cross-links intact.

## 4. Environment & secrets

- No secrets; no network at runtime; SFML supplied via vcpkg/system.
- Data at `%APPDATA%\2DArcadeGame\` (Windows) — [spec-data.md](spec-data.md) §1.

## 5. Rollback

Binary downgrade = install previous release; save data is compatible
(text formats; versioned in roadmap §8 of the release checklist).

## 6. Platform matrix

| Platform | Status |
|---|---|
| Windows (VS2022 + vcpkg) | documented; blocked until assets |
| Linux (GCC + system SFML) | same |
| macOS | same |

## 7. Distribution of the web demo

`demo.html` is a zero-dependency static file — hostable anywhere (GitHub
Pages candidate) once the maintainer opts in; it is a preview, not the
product.