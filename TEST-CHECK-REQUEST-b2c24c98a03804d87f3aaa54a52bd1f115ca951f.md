# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: b2c24c98a03804d87f3aaa54a52bd1f115ca951f
- Purpose: compile Windows x64 / .NET 10 WPF and run full isolated STA SafetyChecks.
- Expected mode: check-only; no ZIP, installer, prerelease, production manifest or release.
- Project graph adjustment: SafetyChecks now references ScenarioForge.Core directly with ScenarioForgeTestBuild=true; project-reference builds are serialized to avoid concurrent writes to Core's generated obj metadata.
