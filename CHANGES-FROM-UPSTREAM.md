# Changes from upstream (Silo-Server/AetherEngine)

Checklist for every upstream merge. One line per modified upstream file.

## Rename pass 1
- `README.md` — CouchNight fork header added at the top (rest of upstream README unchanged).

## Added files (not upstream)
- `CHANGES-FROM-UPSTREAM.md` — this file.

## Notes
- `LICENSE` and all copyright headers are untouched. No code, Package.swift or dependency changes.
- couchnighthq/couchnight-apple still pins `https://github.com/Silo-Server/AetherEngine` @ `f470d8dc610537929c83ef31877287e9d2ad9d28`. That commit is not on any branch of this fork (upstream it is 1 ahead / 12 behind `main`, off-branch), so it must be pushed here (or the app re-pinned to a commit that exists here) before the app's package URL is switched to couchnighthq/AetherEngine.
