# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: f5e7d631bf322e2f66adb9700f4013ebcc353c52
- Purpose: compile the complete Windows x64 / .NET 10 WPF application, run portable WPF-free Core checks, then run the full isolated Windows STA SafetyChecks suite.
- Change under verification: extract the shared Game Hub custom-background cache from ProjectWorkspace into a dedicated WPF app-layer workspace service.
- New synthetic STA checks cover concurrent request de-duplication, frozen bitmap output, no modification of the source image, cache-key refresh when file metadata changes, and the six-entry cache cap.
- Test-only cache inspection/reset hooks and app InternalsVisibleTo are compiled only under SCENARIOFORGE_TEST_BUILD.
- Expected mode: check-only; do not create a Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.19.
