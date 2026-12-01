# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 93ef1a868a7eb15232fb66bcf17dfc0515ee8690
- Purpose: build the full Windows x64 / .NET 10 WPF app, run the WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Extract the persistent Lore-card hyperlink URI contract into WPF-free Core as LoreCardLinkUri.
  - Preserve the existing scenarioforge://lore/{escaped-card-id} scheme/host, URI escaping/unescaping, case-insensitive comparisons, path-derived ID and query/fragment handling.
  - Update RichTextEditor to use Core for URI creation/recognition while retaining WPF hyperlink creation, selection, cursor, mouse interaction and navigation.
  - Add five synthetic portable CoreChecks assertions for round-trip escaping, case-insensitive compatibility, invalid scheme/host/null, empty/whitespace IDs, and query/fragment compatibility.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.20.
