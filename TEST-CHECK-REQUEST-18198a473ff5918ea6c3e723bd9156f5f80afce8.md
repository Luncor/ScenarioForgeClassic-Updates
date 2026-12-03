# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 18198a473ff5918ea6c3e723bd9156f5f80afce8
- Purpose: build the full Windows x64 / .NET 10 WPF app, run the WPF-free Core checks, then run all isolated Windows STA SafetyChecks.
- Changes under verification:
  - Replace the partial multipart Gothic UI Base64 resource loader with one embedded RuntimePack.zip.
  - Verify the ZIP byte length and SHA-256 before opening it; validate the exact 17 PNG assets, README and manifest.
  - Remove obsolete multipart assets and preserve the existing graceful fallback behavior when artwork is missing or invalid.
- Expected mode: check-only; no Test ZIP, installer, prerelease, production manifest or production release.
- Application version remains 0.6.42.
