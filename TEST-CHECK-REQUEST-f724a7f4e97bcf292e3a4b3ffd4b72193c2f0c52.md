# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: f724a7f4e97bcf292e3a4b3ffd4b72193c2f0c52
- Purpose: build the full Windows x64 / .NET 10 app and run the Core, ProductionPath and full isolated WPF/STA safety suites.
- Changes under verification:
  - Single embedded Gothic UI runtime ZIP integration with length, SHA-256 and exact-entry validation.
  - Correct the stale Gothic atlas sample-dimension assertion to match the verified PNG dimensions: portrait 281x356, plaque 285x74, divider 613x116, emblem 96x98.
  - Correct the live-frame resize test so it lays out the initial 316x250 surface before simulating a resize to 632x500.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.42.
