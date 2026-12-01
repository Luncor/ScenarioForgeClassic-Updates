# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 7d9b4d26771ccbda165c111fba429be187b6dfbc
- Purpose: build the full Windows x64 / .NET 10 WPF app, run portable CoreChecks and the complete isolated Windows STA SafetyChecks suite.
- Change under verification: extract the project tab header's visual tree into ProjectTabHeaderView while keeping project-ID lookup, TabItem ownership and the actual close/confirmation workflow in MainWindow.
- Seven synthetic STA assertions cover the header border/radius/padding, text layout/trimming, close-button size/glyph/tooltip/transparent treatment, and that the provided close callback runs exactly once only after a button click.
- Prior post-0.6.19 safety, Core, workspace layout and keyboard policy work remains in the same source revision.
- Expected mode: check-only; skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
