# Scenario Forge handled PreviewTextInput capture — check-only

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: d4bac3fb89a359efa6450ce6c198283503abba7d
- Application source version: 0.6.23
- Follow-up to the prior check-only run for source 1911943232c8fd22f93070649f7d24ebefd64738. The regression showed the test's synthetic PreviewTextInput was not captured through the regular instance event subscription, so the pending format snapshot remained empty and the new range styler had nothing to apply.
- Correction: subscribe to TextCompositionManager.PreviewTextInputEvent through AddHandler with handledEventsToo=true, matching the already handled-events-too TextInput subscription.
- The STA helper now asserts that PreviewTextInput actually captured the pending toolbar-format snapshot before it dispatches TextInput. This separates an event-capture failure from a later range/style failure.
- Required exact-source check: Windows x64/.NET 10 build, CoreChecks, ProductionPathChecks and full STA SafetyChecks.
- Mode: check-only. No ZIP, installer or release.
- No production main change or real user project access.
