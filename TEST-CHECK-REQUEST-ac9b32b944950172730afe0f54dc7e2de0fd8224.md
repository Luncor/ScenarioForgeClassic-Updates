# Scenario Forge exact-source Windows check request

- Private repository: `Luncor/ScenarioForge`
- Source branch: `refactor/main-window-god-class`
- Exact source SHA: `ac9b32b944950172730afe0f54dc7e2de0fd8224`
- Purpose: validate the LoreCardOrderingService Core extraction and ProjectWorkspace integration.
- Expected mode: check-only

Run the Windows x64/.NET 10 application build, portable CoreChecks and isolated STA SafetyChecks against this exact SHA.

Explicitly skip the Test ZIP, installer, Test prerelease, production manifest and production release. Do not publish or update any application package.
