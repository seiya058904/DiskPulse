---
name: diskpulse-release
description: Use ONLY when preparing a DiskPulse release, bumping version.txt, running full Windows installer smoke tests, or tagging/publishing a GitHub Release.
---

# DiskPulse Release Gate

1. `version.txt` is the sole SemVer source (enforced across EXE, NSIS, tag, and `origin/main` ancestry by `scripts/verify.ps1` and `.github/workflows/release.yml`).
2. Run `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\verify.ps1 -IncludeInstaller` and build artifacts via `build-release.ps1` and `build-installer.ps1`.
3. Full installer install/uninstall smoke touches Desktop/Start Menu — run as extended Windows QA and verify `%LOCALAPPDATA%\DiskPulse\data` survives uninstall/upgrade.
4. Before any version metadata edit, commit, push, tag, or GitHub Release, propose the SemVer and ask explicitly: `"Ready to publish DiskPulse vX.Y.Z. Authorize release?"`. Stop immediately on conflicts, non-fast-forward/force-push, or ambiguous state.
