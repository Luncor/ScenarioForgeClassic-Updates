# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: d53b9f492cb1aebf5340e2a392d9343b20185af0
- Purpose: compile the Windows x64 / .NET 10 WPF application, run portable WPF-free Core checks, then run the complete isolated Windows STA SafetyChecks suite.
- Change under verification: move the Lore icon picker from ProjectWorkspace into Views/Dialogs. The old and new text/choice dialogs also remain extracted into that folder.
- Preserve icon ordering, all primary and additional library choices, case-insensitive duplicate suppression, selected-icon highlighting, the 7-column grid, scrolling, existing icon rendering and all call-site behavior.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.19.
