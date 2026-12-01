# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: ec312e303d5afeadb73bc06de40294c5e1d0b01a
- Purpose: build the full Windows x64 / .NET 10 WPF app, run the WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Extract the Introduction title-cased candidate-name discovery rule from RichTextEditor into the WPF-free Core IntroductionNameDiscoveryService.
  - Keep project-local dictionary path creation, dictionary file reads/writes, Hunspell allowlist updates, editor text capture and lifecycle handling in the WPF app.
  - Add six synthetic portable CoreChecks assertions for null/empty input, lowercase and uppercase-only filtering, minimum/title-case behavior, Unicode/hyphen/apostrophe handling, case-insensitive stable deduplication, and source-order preservation.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.20.
