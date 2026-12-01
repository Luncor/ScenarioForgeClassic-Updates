# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: aebc42a5e233ee21e3c62d0d91c6bb0c81f1e4ea
- Purpose: build the full Windows x64 / .NET 10 WPF application, run portable CoreChecks and the complete isolated Windows STA SafetyChecks suite.
- Change under verification: add isolated STA validation for the already-existing KeyboardShortcutService. No application shortcut behavior or implementation has been changed.
- Tests cover the eight built-in definitions, default settings normalization, canonical modifier/key formatting, disabled shortcuts, case-insensitive IDs, preserved legacy dictionary entries, invalid/unsafe chord rejection, and fallback for malformed custom settings.
- Expected mode: check-only; skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
