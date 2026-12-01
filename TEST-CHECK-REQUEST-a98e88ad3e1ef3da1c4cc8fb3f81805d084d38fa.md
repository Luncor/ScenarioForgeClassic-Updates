# Scenario Forge typing-range boundary correction — check-only

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: a98e88ad3e1ef3da1c4cc8fb3f81805d084d38fa
- Application source version: 0.6.23
- Follow-up to prior check-only run 46588815712: real toolbar focus and typing-format assertions passed, but the new regression caught that character-count offset arithmetic could include adjacent pre-existing Run content at a WPF run boundary.
- Correction: capture the actual insertion TextPointer before WPF inserts text (backward gravity), then style only the range from that saved pointer to the post-insertion caret. Do not infer the start by subtracting the TextInput string length.
- Added separate preservation assertions with explicit actual-format diagnostics for the preceding and following existing Runs.
- Required: exact-source Windows x64/.NET 10 build, CoreChecks, ProductionPathChecks and full STA SafetyChecks.
- Mode: check-only. No ZIP, installer or release.
- No production main change or real user project access.
