# Scenario Forge rich-text input diagnostic — check-only

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: 963d40f966bf768a8dd26dd7c979eeb0928855d1
- Application version: 0.6.23
- Previous source 6b5918205d9b966e149708e32113278e77737e8c compiled and passed Core/ProductionPath checks, but the first toolbar→typing STA assertion failed.
- This checkpoint adds temporary diagnostic reporting around the exact PreviewTextInput snapshot and TextInput formatting path. The failing assertion now reports whether the TextInput handler ran, whether the inserted text range was found, and any mismatch or exception.
- No new behavioural assumption is being introduced in this checkpoint; it is intended to isolate the failing stage before another fix is attempted.
- Required checks: Windows x64/.NET 10 build; CoreChecks; ProductionPathChecks; STA SafetyChecks.
- Mode: [test-check], no ZIP, installer or release.
- Production main and user project data must remain untouched.


Trigger exact-source Windows check.
