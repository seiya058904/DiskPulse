---
name: diskpulse-browser-qa
description: Use when running DiskPulse dashboard browser QA (Invoke-DiskPulseBrowserQA.ps1) or runtime diagnostics/profiling (DISKPULSE_PROFILE, DISKPULSE_DATA_ROOT).
---

# DiskPulse Browser QA & Runtime Diagnostics

- Always use isolated `DISKPULSE_DATA_ROOT` (never touch real `%LOCALAPPDATA%\DiskPulse\data`).
- Diagnostics env vars: `DISKPULSE_PROFILE=1` (writes `runtime/last-profile.json` & `runtime/last-run.log`), `DISKPULSE_SILENT=1`, `DISKPULSE_NO_OPEN=1`.
- Browser QA: `powershell -NoProfile -ExecutionPolicy Bypass -File tests\browser\Invoke-DiskPulseBrowserQA.ps1 -HtmlPath <generated-html>` (headless Chrome/Edge checks against `src/dashboard/`). Refer to `PRODUCT.md` and `DESIGN.md` for visual constraints.
