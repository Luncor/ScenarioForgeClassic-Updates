# Scenario Forge final grouped Windows Test build request — 0.6.21

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: e5fa890b93f73fc356fd4a54786edd4fcb8b1cde
- Application source version: 0.6.21
- Purpose: one final Windows x64 / .NET 10 build and complete automated validation for the combined God Class + Core refactor, followed by one isolated Test ZIP for the user's single grouped acceptance.
- Required workflow checks:
  - Build the WPF application/test dependencies.
  - Run ScenarioForge.CoreChecks.
  - Run ScenarioForge.ProductionPathChecks.
  - Run Windows STA ScenarioForge.SafetyChecks.
  - Build the isolated ScenarioForge-Test-0.6.21.zip only after all checks pass.
  - Verify the isolated executable, Test profile notes/launcher and absence of any production installer.
- Expected mode: Test build. Publish one isolated prerelease only after successful checks.
- Explicit exclusions: no production installer, no production update manifest, no production release, no changes to private repository main, and no user project-data access.
- The previous 0.6.20 Test prerelease is historical and is not the acceptance package.
