# Scenario Forge isolated Windows check request

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: be319ef0b726ce17eba8d5f20a406c61c7a2899c
- Purpose: compile Windows x64 / .NET 10 WPF and run the full isolated STA SafetyChecks suite after introducing ScenarioForge.Core.
- Expected mode: check-only.
- Test ZIP / installer / prerelease / production release: not requested.
- Production update manifest: not requested.

Core migration scope:
- New net10.0 WPF-free ScenarioForge.Core project.
- Existing app/Core namespaces preserved.
- AppPaths and Models moved together.
- AtomicFileWriter, pure workspace coordinators, session/layout helpers, PageTransitionPlanner, UnicodeEmojiCandidateDetector and ProjectLibraryEntryFactory moved.
- ScenarioForge app references Core; Test-build compilation constant is forwarded.
- Existing STA test runner remains in place and is granted internal access.
