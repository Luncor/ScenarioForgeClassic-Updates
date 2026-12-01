# Scenario Forge isolated Test build request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 439d0a4c38a7112f974ae51f3299dbb36f8b0800
- Application version: 0.6.20
- Build mode: isolated Test package only.
- Purpose: produce one combined Windows x64 Test ZIP for the full post-0.6.19 engineering batch, for grouped manual acceptance.
- Required workflow: full Windows x64 build, CoreChecks, isolated STA SafetyChecks, Test ZIP creation, package identity/content verification and Test prerelease publication.
- Must remain test-only: the package uses the separate ScenarioForge-Test profile/project root and has production updating disabled.
- Explicitly forbidden for this request: production installer, production app restore/publish, production latest.json/update manifest, production release/tag and production main integration.
- Exact-source check-only predecessor: 92a6d014b3c5d401c622bd72c0b6194bc5a3857f — 55 Core PASS, 922 Windows STA PASS, run 46554057669.
- Grouped manual acceptance is still required after publication. Do not claim user acceptance from automated checks.
