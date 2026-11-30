# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 6a2346b5a16cf1130c898a3e62dfdc1c8c58dbc7
- Purpose: compile Windows x64 / .NET 10 WPF and run full isolated STA SafetyChecks after simplifying Core project-reference property propagation.
- Expected mode: check-only.
- Test ZIP / installer / prerelease / production release: not requested.
- Previous two runs failed at Core compilation because two MSBuild processes contended for the same generated editorconfig file. The explicit ProjectReference AdditionalProperties metadata has been removed so global Test-build properties inherit normally.
