# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: a7afc220ece3fe334b7292da2e4d3f3431e1cef7
- Purpose: build the full Windows x64 / .NET 10 WPF app, run WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Move the in-memory, read-only `MissingReferenceService` and its `MissingReferenceIssue` finding record from the WPF application into `ScenarioForge.Core/Services`.
  - Preserve the existing `ScenarioForge.Services` namespace, public API, result text/keys, ID comparison rules, handling of blank/legacy links, title fallbacks and stable result ordering; keep ProjectWorkspace call sites unchanged.
  - Add twelve synthetic portable CoreChecks assertions for valid/case-insensitive links, missing and blank category references, missing/blank/duplicate Lore links, missing task links, legacy null collections, fallback titles, deterministic ordering, non-mutation and null argument guards.
  - No real project folder, user-authored text or project file is accessed.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.20.
