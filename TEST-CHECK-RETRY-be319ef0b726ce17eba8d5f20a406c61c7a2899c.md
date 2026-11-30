# Scenario Forge isolated Windows check retry

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: be319ef0b726ce17eba8d5f20a406c61c7a2899c
- Purpose: retry Windows x64 / .NET 10 build and full isolated STA checks.
- Expected mode: check-only.
- No Test ZIP, installer, prerelease or production release.
- Previous attempt stopped because the Core project's generated editorconfig file was temporarily locked by another process; no C# compiler diagnostic or source-code error was reported.
