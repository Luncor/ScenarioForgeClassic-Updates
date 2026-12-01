# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 7538363bf01cfa5ad16e483473dc2f5ad1c9bbd9
- Purpose: build the full Windows x64 / .NET 10 WPF app, run WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Move `AssetLibraryUsageSeedFactory` unchanged in behavior from the WPF application to WPF-free Core under `ScenarioForge.Core/Features/Library`.
  - Preserve the method signature, namespace, translated labels supplied by the caller, project-cover/card/main/profile/extra reference order, blank-reference filtering, exact 1.01 / 0.01 custom-framing thresholds and current-culture two-decimal zoom label.
  - Keep the ProjectWorkspace call site on the UI thread; disk enumeration, file metadata access and hashing remain in the existing background asset-index flow.
  - Add eleven synthetic portable CoreChecks assertions for ordering, labels, zoom/offset formatting, strict threshold boundaries, blank/null legacy metadata, non-mutation, duplicates and null argument rejection.
  - Do not access real user project folders or authored content.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.20.
