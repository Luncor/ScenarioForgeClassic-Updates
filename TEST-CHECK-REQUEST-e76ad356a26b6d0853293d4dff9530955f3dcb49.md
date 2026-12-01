# Scenario Forge rich-text typing regression — TextChanged commit path

- Private source repository: Luncor/ScenarioForge
- Source branch: refactor/main-window-god-class
- Exact source SHA: e76ad356a26b6d0853293d4dff9530955f3dcb49
- Application version: 0.6.23
- Root cause confirmed in WPF source: RichTextBox's TextEditorTyping.OnTextInput queues the insertion at DispatcherPriority.Background. A bubbling TextInput handler on the parent therefore runs before the document is changed.
- Implementation now captures the selected formatting during PreviewTextInput, queues input text and format snapshots, and applies them only from the RichTextBox TextChanged event using TextChange symbol offsets.
- The matching code verifies the exact inserted text before formatting. It handles individual characters or batches, keeps the typing format stable across queued WPF input items, and safely drops unmatched composition events at ApplicationIdle.
- Real Win32 Unicode SendInput STA tests verify bold and multiple formats for every inserted character, blank-document and empty-paragraph typing, and preservation of neighboring Runs.
- Existing multiline Unicode paste handling and toolbar scroll restoration are unchanged.
- Required checks: Windows x64/.NET 10 build; CoreChecks; ProductionPathChecks; STA SafetyChecks.
- Mode: [test-check], no ZIP, installer or release.
- Production main and user project data must remain untouched.

Trigger exact-source Windows check.
