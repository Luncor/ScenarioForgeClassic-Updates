# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 964b9ae51da5be6f1005298dbe2b56a4f3cf52e2
- Purpose: compile the Windows x64 / .NET 10 WPF application, run portable WPF-free Core checks, then run the complete isolated Windows STA SafetyChecks suite.
- Change under verification: move the existing ProjectWorkspace text prompt and category-choice dialog definitions into Views/Dialogs without changing their existing visual or interaction behavior.
- Expected mode: check-only; do not create a Test ZIP, installer, prerelease, production manifest or production release.
- App version remains 0.6.19.
