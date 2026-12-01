# Scenario Forge 0.6.22 rich-text typing-format regression recheck

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 2eef12a64c6f4fb2bcf8e2b56135e27c7b4ab6d9
- Application version: 0.6.22
- Purpose: re-run the Windows STA typing-format regression with actual WPF TextInput rather than TextRange.Text, which is a document-editing API and does not apply WPF spring-loaded typing formatting.
- Coverage: verify selected white text, 60 pt, bold and italic formatting survives moving the caret into a differently formatted run and reaches typed text; verify existing runs remain unchanged; verify 60 pt typed into a blank document.
- Required: build app/tests, run CoreChecks, ProductionPathChecks and Windows STA SafetyChecks.
- Mode: check-only, no Test ZIP or release.
- No production installer, manifest, release, main-branch change or user project access.
