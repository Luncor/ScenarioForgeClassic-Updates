# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: cb5f7f576a2e2397861542fb61e81eb0fda12619
- Purpose: build the complete Windows x64 / .NET 10 WPF application, run the WPF-free Core checks, then run the full isolated Windows STA safety suite.
- Change under verification: extract the common third-column editor border and Codex/Game Hub editor heading into WorkspaceEditorSurfaceView. The existing editor host remains owned by ProjectWorkspace.
- Nine synthetic STA assertions verify Classic/Codex/Game Hub padding, backgrounds, frames, corner radius, title/header text and brushes, row placement and retention of the same original editor host.
- Previously validated post-0.6.19 changes (Core, Lore diagnostics, ZIP checks, history/dialogs, backdrop cache and Game Hub shell) remain in this exact source revision.
- Expected mode: check-only; skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
