# Scenario Forge exact-source Windows check request

- Private repository: `Luncor/ScenarioForge`
- Source branch: `refactor/main-window-god-class`
- Exact source SHA: `30553090404ca8fcd63474de3522f27dad1f41ba`
- Purpose: final validation of LoreCardOrderingService Core extraction, including nullable active-category compatibility.
- Expected mode: check-only

Run the Windows x64/.NET 10 application build, portable CoreChecks and isolated STA SafetyChecks against this exact SHA.

Explicitly skip the Test ZIP, installer, Test prerelease, production manifest and production release. Do not publish or update any application package.
