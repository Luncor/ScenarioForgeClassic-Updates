# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: dc60329e13f31a6bf10febb46401d8c492a9a440
- Purpose: build the full Windows x64 / .NET 10 WPF application, run portable CoreChecks and the complete isolated Windows STA SafetyChecks suite.
- Change under verification: the new WorkspaceEditorSurfaceView and WorkspaceCardListColumnView components extracted from ProjectWorkspace.BuildLayout.
- Fifteen STA assertions cover Classic/Codex/Game Hub editor and middle-column geometry, styling, brush references, title/header text, scroll host attachment, and delegated Add-button behavior.
- Prior validated work (Lore diagnostics, ZIP tests, Core extraction, card history, dialogs, Game Hub backdrop cache and chronicle shell) remains present.
- Expected mode: check-only; skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
