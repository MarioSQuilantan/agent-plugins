---
name: flutter-add-maestro-test
description: Writes and runs Maestro QA flows for Flutter screens, with Semantics identifiers, a .maestro workspace, and the Maestro MCP server. Use when the project opted into Maestro and a screen or user journey was added or changed, or when the user asks for Maestro or QA flows. Do not use when Maestro is not installed.
metadata:
  model: manual
  last_modified: Wed, 23 Dec 2026 18:45:00 GMT
---
# Testing Flutter Screens with Maestro

Follow the Flutter Maestro QA rule and, when the project uses it, the Flutter Architecture rule. Maestro checks user journeys from outside the app. Keep widget and Cubit tests, and use `flutter-add-integration-test` only when the user asks for `integration_test` or the change belongs to a suite the project already has.

## Contents
- [Check first](#check-first)
- [Workflow](#workflow)
- [Semantics identifiers](#semantics-identifiers)
- [Workspace and flows](#workspace-and-flows)
- [Build and install](#build-and-install)
- [Run and diagnose](#run-and-diagnose)

## Check first

1. **Opt-in.** Look for `Maestro: enabled` or `Maestro: disabled` in `AGENTS.md`, then for a `.maestro/` folder. `disabled` wins. When the user asks for Maestro, write `Maestro: enabled` in `AGENTS.md`. When neither exists and the user did not ask, stop.
2. **Installed.** Use the Maestro MCP tools, or `command -v maestro`. When neither is there, say so in one line and stop. Do not install it unless asked.
3. **Platform.** Maestro runs Flutter apps on Android, iOS, and web, not desktop. On web, call `SemanticsBinding.instance.ensureSemantics()` at startup, or Maestro finds no elements.

## Workflow

- [ ] **1. Criteria.** Use the acceptance criteria the user gave. Without them, write them from the request, state them, and do not invent behavior.
- [ ] **2. Identifiers.** Name the elements the flow touches and add `Semantics(identifier: ...)`.
- [ ] **3. Workspace.** Create `.maestro/config.yaml` when it is missing.
- [ ] **4. Flow.** Write one flow per journey, with an assertion for each criterion. For an adjustment, start from the existing flow.
- [ ] **5. Verify.** Run `flutter analyze` and `flutter test`, and fix what fails. A project without tests has nothing to run; say so.
- [ ] **6. Build.** Build and install the app under test.
- [ ] **7. Run.** `list_devices`, then `inspect_screen`, then `run`.
- [ ] **8. Report.** State which criteria passed, which failed, and which did not run, with the platform and flavor.

## Semantics identifiers

- Wrap only what a flow taps, types into, or asserts: buttons, fields, switches, error messages, list items.
- Name them `<screen>_<element>_<type>` in English: `login_email_field`, `login_submit_button`, `login_error_text`.
- A shared widget in `core/widgets/` takes the identifier as a parameter, so two screens never repeat one.
- `identifier` is not read by screen readers. It does not replace accessibility labels.
- In an existing app, add identifiers only to the screens the change or the request covers.

```dart
Semantics(
  identifier: 'login_submit_button',
  child: FilledButton(onPressed: onSubmit, child: const Text('Sign in')),
)
```

```dart
// core/widgets/primary_button.dart
class PrimaryButton extends StatelessWidget {
  const PrimaryButton({
    required this.label,
    required this.onPressed,
    this.identifier,
    super.key,
  });

  final String label;
  final VoidCallback? onPressed;
  final String? identifier;

  @override
  Widget build(BuildContext context) => Semantics(
        identifier: identifier,
        child: FilledButton(onPressed: onPressed, child: Text(label)),
      );
}
```

## Workspace and flows

```text
.maestro/
├── config.yaml
├── flows/       # one journey per file
└── subflows/    # shared steps, run only through runFlow
```

Without `config.yaml`, Maestro runs only the top-level files of the folder and finds none of these.

```yaml
# .maestro/config.yaml
flows:
  - "flows/**"
```

```yaml
# .maestro/flows/login.yaml
appId: ${APP_ID}
---
- launchApp:
    clearState: true
    clearKeychain: true
- tapOn:
    id: "login_email_field"
- inputText: ${TEST_EMAIL}
- tapOn:
    id: "login_password_field"
- inputText: ${TEST_PASSWORD}
- tapOn:
    id: "login_submit_button"
- extendedWaitUntil:
    visible:
      id: "home_title_text"
    timeout: 10000
```

- Select by `id`. Use `text` only when the criterion is about the text itself. A `text` matcher must match the whole string.
- Start each flow from a known state. `clearState` does not clear the iOS keychain, where secure storage keeps the session; `clearKeychain` does.
- Wait with `extendedWaitUntil`, not with fixed sleeps.
- Pass `APP_ID`, credentials, and URLs as variables (`env` in the MCP `run` tool, `-e NAME=value` in the CLI). Never commit or print real credentials. Use a test account.
- On Android, `inputText` does not accept non-ASCII characters. Keep typed test data in ASCII.
- Call `cheat_sheet` before using a command that is not shown here.

## Build and install

Use the development flavor when the project has flavors, and the matching application ID as `APP_ID`.

```bash
# Android
flutter build apk --debug
adb -s <device_id> install -r build/app/outputs/flutter-apk/app-debug.apk

# Android, flavor dev
flutter build apk --debug --flavor dev -t lib/main_dev.dart
adb -s <device_id> install -r build/app/outputs/flutter-apk/app-dev-debug.apk

# iOS simulator (macOS)
flutter build ios --simulator --debug
xcrun simctl install <device_id> build/ios/iphonesimulator/Runner.app
```

With flavors on iOS, add `--flavor <flavor> -t lib/main_<flavor>.dart` to the build.

Rebuild and reinstall after each change to the app. Maestro tests what is installed.

## Run and diagnose

Use the Maestro MCP tools: `list_devices`, `inspect_screen`, `run` with `files` or `dir`, and `take_screenshot`. Every device tool needs a `device_id`. Ask the user to boot a device when none is connected. Without the MCP server, run `maestro test -e APP_ID=<id> .maestro/`.

On Android, clear the log with `adb -s <device_id> logcat -c` before each run, so it holds only that run.

When a flow fails, find out what failed before editing anything:

| Evidence | Cause | Fix |
| --- | --- | --- |
| The identifier is not in `inspect_screen` | Missing `Semantics`, or the element is off screen | Add it, or use `scrollUntilVisible` |
| The screen shows an error or the wrong state | App | Fix the Dart code |
| The app closed | App crash | Read `adb -s <device_id> logcat -d flutter:V AndroidRuntime:E '*:S'` |
| The app behaves as the criteria say | Flow | Fix the selector or the wait |

Stop after four attempts on the same failure and report what is still failing. Never pass a flow by removing or weakening what it checks.
