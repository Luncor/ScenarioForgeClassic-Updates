# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 585fd6e8c5c25976dbcd453dd87053e02e64ff40
- Purpose: build the full Windows x64 / .NET 10 WPF app, run portable CoreChecks and the complete isolated Windows STA SafetyChecks suite.
- Correction under verification: replace the invalid SizeChangedEventArgs test constructor with real WPF Measure/Arrange passes at two viewport sizes and assert the existing tile-metric callback receives the exact ScrollViewer and WrapPanel.
- Other included changes: remove one unused Game Hub panel brush; correct nullable TaskCompletionSource test declarations and tooltip equality; complete BuildLayout/MainWindow responsibility review; update CHANGELOG, GOD-CLASS-REFACTOR-TODO and CURRENT-STATE.
- Expected mode: check-only; skip Test ZIP, installer, prerelease, production manifest and production release.
- Application version remains 0.6.19.
