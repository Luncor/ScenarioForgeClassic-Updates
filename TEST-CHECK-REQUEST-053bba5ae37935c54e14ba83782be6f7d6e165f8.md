# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 053bba5ae37935c54e14ba83782be6f7d6e165f8
- Purpose: compile Windows x64 / .NET 10 WPF and run the full isolated STA SafetyChecks suite.
- Expected mode: check-only.
- Test ZIP / installer / release: not requested.
- Production update manifest: not requested.

Scope: verify Lore-card unreadable-file diagnostics and preservation; ZIP path traversal, symlink, duplicate-entry, 100,000-entry limit, destination collision and registered-ID rejection checks.
