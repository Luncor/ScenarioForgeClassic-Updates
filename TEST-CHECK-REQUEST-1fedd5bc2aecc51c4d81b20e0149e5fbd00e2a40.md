# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 1fedd5bc2aecc51c4d81b20e0149e5fbd00e2a40
- Purpose: build the full Windows x64 / .NET 10 WPF app, run WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Add a guarded Lore-card loader for project-asset mutations. It rejects the operation when any Lore card JSON cannot be read instead of silently omitting a potentially image-bearing card.
  - Make `JsonStore.IsProjectAssetInUse` fail closed for unreadable Lore cards, protecting `DeleteUnusedAsset`.
  - Preflight every persisted Lore card at the start of duplicate-image merge, before any Introduction, manifest, card, usage-index, asset-record or duplicate-file change.
  - Move ProjectWorkspace's in-memory reference updates until after the merge service succeeds; include profile-background references in the in-memory refresh.
  - Add synthetic Windows STA checks proving deletion and duplicate merging are rejected with corrupt cards, the original card/image bytes remain unchanged, and a rejected merge performs no partial Introduction or manifest writes.
  - No real project folder or user-authored content is accessed.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.20.
