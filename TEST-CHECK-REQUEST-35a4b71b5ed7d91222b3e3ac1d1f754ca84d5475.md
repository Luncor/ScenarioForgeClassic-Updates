# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 35a4b71b5ed7d91222b3e3ac1d1f754ca84d5475
- Purpose: compile Windows x64 / .NET 10 WPF, run the new WPF-free Core checks, then run the full isolated STA SafetyChecks.
- Expected mode: check-only; no ZIP, installer, prerelease, production manifest or release.
- New portable Core test project has no external NuGet test-framework dependency.
- Lore Back/Forward history was extracted into ScenarioForge.Core while project loading, saving, deletion, and WPF controls remain in ProjectWorkspace.
