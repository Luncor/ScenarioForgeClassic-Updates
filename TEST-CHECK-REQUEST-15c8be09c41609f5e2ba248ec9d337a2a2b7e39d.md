# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 15c8be09c41609f5e2ba248ec9d337a2a2b7e39d
- Purpose: build the full Windows x64 / .NET 10 WPF app, run portable CoreChecks and the complete isolated Windows STA SafetyChecks.
- Change under verification: extract the three-column workspace grid and optional Game Hub background/veil z-order into WorkspaceColumnsView.
- Preserve Classic/Codex/Game Hub column widths and the exact sidebar/middle/editor control instances and columns. Preserve backdrop z-indices (-2/-1), 3-column span and the deferred custom-background load against the fully composed workspace grid.
- Seven synthetic STA assertions cover Classic/Codex/Game Hub widths, component identity/placement, overlay ordering and valid composition without optional overlays.
- Earlier layout-view and other post-0.6.19 source changes remain included.
- Expected mode: check-only; skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
