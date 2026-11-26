# DiskPulse — Repository Guidelines

## 1. Source of Truth & Core Workflow
- Zero-dependency Windows disk monitor (PowerShell 5.1+, inline C# scanner, C# launcher, NSIS installer). Canonical source lives in `src/`, version in `version.txt`, specs in `PRODUCT.md`/`DESIGN.md`.
- **Never hand-edit `check.bat`**: edit `src/` and regenerate via `scripts\build-check.ps1`.
- **On-demand Skills**: release/SemVer/installer smoke → `.agents/skills/diskpulse-release/SKILL.md`; browser QA & runtime profiling → `.agents/skills/diskpulse-browser-qa/SKILL.md`.

## 2. Commands
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\build-check.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File build-release.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File build-installer.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\verify.ps1            # canonical local + CI gate (add -IncludeInstaller for NSIS)
powershell -NoProfile -ExecutionPolicy Bypass -File tests\Invoke-DiskPulseTestSuite.ps1
```

## 3. Coding & Platform Gotchas
- **PowerShell 5.1 compatible**: `Set-StrictMode -Version Latest`, `$ErrorActionPreference = "Stop"`; no PS7-only syntax (`??`, `[string]::Take`, etc.).
- **Here-string trap**: `src/powershell/App.ps1` wraps dashboard HTML in a single-quoted here-string — never place a line starting with `'@` in `src/dashboard/*`.
- **ASCII-only**: `DiskPulse.vbs` and `configure-ai.bat` must remain pure ASCII.
- **XSS/DOM**: update DOM via `element()` or `textContent` only; never use `innerHTML`.

## 4. Safety, Data & Behavioral Invariants
- **Preserve semantics**: do not alter scanning logic, Volume GUID/SUBST dedup, history retention, baseline selection, status thresholds, or dashboard data flow without explicit authorization. Scanner must keep fixed-drive root+L1/L2 scope, reparse-point exclusion, transient-missing tolerance, and honest partial/failed states.
- **Packaged lifecycle & user data**: current-user permissions only (no admin elevation). `%LOCALAPPDATA%\DiskPulse\data` must survive upgrade and uninstall; extraction is hash-verified and atomic; migration is idempotent, non-destructive, and skips reparse points. Never mutate real user runtime data during tests or QA.
- **Persistence**: atomic writes for CSV/HTML/`Write-AtomicJson`; `scans.jsonl` compaction preserves running and snapshot-backed events.
- **AI security**: strictly opt-in; DPAPI-only secret storage; never leak API keys to HTML/logs/tests/commits; HTTPS for remote endpoints (loopback HTTP only); `-MaximumRedirection 0` with no Authorization forwarding; sanitize untrusted AI output via `ConvertTo-DiskPulseSafeJSON`; tests must never call real AI providers or external networks.
- **Releases**: version bumps and tags also require explicit authorization. For any release load `.agents/skills/diskpulse-release/SKILL.md`.
