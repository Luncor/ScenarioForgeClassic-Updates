# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 602689cd67a361848a07fab98e4255bffbf3c663
- Purpose: Windows x64 / .NET 10 application build, portable CoreChecks and complete isolated Windows STA SafetyChecks.
- Included source work: FictionlabExportService and FictionlabExportOptions moved into WPF-free Core; 14 portable export formatter assertions added. Existing project snapshot capture, Fictionlab export dialog and output-file writing remain in the app.
- Expected mode: check-only.
- Explicitly skip: Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.20.
- User manual Windows acceptance is deferred until the complete God Class + Core batch is ready.
