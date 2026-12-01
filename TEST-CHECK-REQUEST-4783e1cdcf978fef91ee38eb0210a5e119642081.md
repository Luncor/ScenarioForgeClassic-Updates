# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 4783e1cdcf978fef91ee38eb0210a5e119642081
- Purpose: Windows x64 / .NET 10 application build, portable CoreChecks and complete isolated Windows STA SafetyChecks.
- Included source work: FictionlabExportService and FictionlabExportOptions moved into WPF-free Core; 14 portable export formatter assertions added. A test-only expected newline was corrected to match the existing LF continuation separator in Markdown descriptions; application export code is unchanged.
- Expected mode: check-only.
- Explicitly skip: Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.20.
- User manual Windows acceptance is deferred until the complete God Class + Core batch is ready.
