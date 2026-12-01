# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: f8d49aeabe377095b609dba960dfbdfebb4625e8
- Purpose: build the full Windows x64 / .NET 10 WPF app, run the WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Extract editor surface (Classic, Codex and Game Hub variants) into WorkspaceEditorSurfaceView; preserve the exact original editor host and style geometry.
  - Extract the workspace middle/card-list column into WorkspaceCardListColumnView; retain its live ItemsPanel, title, Add button, style variants, button callback, automation label and scroll activation behavior.
  - Replace ambiguous Single extension calls in the new editor surface tests with exact child indices.
- Both visual components have dedicated synthetic STA checks. The existing dialog, backdrop cache, Game Hub shell and safety suites remain part of this same source checkpoint.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.19.
