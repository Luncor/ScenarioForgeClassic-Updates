# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 92a6d014b3c5d401c622bd72c0b6194bc5a3857f
- Purpose: full Windows x64 / .NET 10 WPF build, portable CoreChecks and complete isolated Windows STA SafetyChecks.
- Included final correction: remove the unreliable detached visual-tree SizeChanged simulation. Keep ProjectLibraryTabView's original SizeChanged and Loaded event handlers unchanged; retain eight deterministic STA assertions for its visual composition, Classic/Codex layout, ordering and action callbacks.
- Other included work: remove unused Game Hub panel brush allocation; correct nullable test task declarations and tooltip equality; document the completed BuildLayout and MainWindow boundary review; accurately record prior test-only failures and outcomes.
- Expected mode: check-only. Skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
