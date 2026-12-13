---
name: flutter-add-integration-test
description: Configures Flutter Driver for app interaction and converts MCP actions into permanent integration tests. Use when adding integration testing to a project, exploring UI components via MCP, or automating user flows with the integration_test package.
metadata:
  model: models/gemini-3.1-pro-preview
  last_modified: Sun, 25 Oct 2026 22:50:00 GMT
---
# Implementing Flutter Integration Tests

Follow the Flutter Architecture rule when the project uses it: pages live under `lib/ui/<screen>/<screen>_page.dart`, child widgets under `widgets/`, and UI Cubits under `cubits/` or `shared/cubits/`. Assert pages and flows; do not require `getIt` inside widgets under test beyond `configureDependencies` at app start.

## Contents
- [Project Setup and Dependencies](#project-setup-and-dependencies)
- [Interactive Exploration via MCP](#interactive-exploration-via-mcp)
- [Test Authoring Guidelines](#test-authoring-guidelines)
- [Execution and Profiling](#execution-and-profiling)
- [Workflow: End-to-End Integration Testing](#workflow-end-to-end-integration-testing)
- [Examples](#examples)

## Project Setup and Dependencies

Configure the project to support integration testing and Flutter Driver extensions.

1. Add required development dependencies to `pubspec.yaml`:
   ```bash
   flutter pub add 'dev:integration_test:{"sdk":"flutter"}'
   flutter pub add 'dev:flutter_test:{"sdk":"flutter"}'
   flutter pub add 'dev:flutter_driver:{"sdk":"flutter"}'
   ```
2. Enable the Flutter Driver extension only in a dedicated `lib/main_driver.dart`. Do not add it to `main.dart` or `main_<flavor>.dart`; that ships the extension in release builds. Do not name the file `main_test.dart`; in a project with flavors, `main_<flavor>.dart` names flavor entry points.
   - Import `package:flutter_driver/driver_extension.dart`.
   - Call `enableFlutterDriverExtension();`, then the project's `bootstrap(...)`.
3. Add `Key` parameters (e.g., `ValueKey('login_button')`) to critical widgets in the application code to ensure reliable targeting during tests.

## Interactive Exploration via MCP

Use the Dart/Flutter MCP server tools to interactively explore and manipulate the application state before writing static tests.

- **Start the app**: Run `flutter run -t lib/main_driver.dart`. The Dart MCP server has no `launch_app` tool.
- **Connect**: Call the `dtd` tool with `listDtdUris`, then `connect` with that URI. A DTD whose working directory looks like a home directory is an IDE session. `hot_reload`, `widget_inspector`, and `flutter_driver_command` need that connection. Pass `appUri` when more than one app is connected.
- **Inspect**: Call `widget_inspector` with command `get_widget_tree` to discover available `Key`s, `Text` nodes, and widget `Type`s.
- **Interact**: Call `flutter_driver_command` with `tap`, `enter_text`, or `scroll`. Those commands need `finderType` and the matching finder field.
- **Wait**: Call `flutter_driver_command` with `waitFor`, or `get_health`, when navigating or triggering animations.
- **Troubleshoot Unmounted Widgets**: If a widget is not found in the tree, it may be lazily loaded in a `SliverList` or `ListView`. Call `flutter_driver_command` with `scroll` or `scrollIntoView` to force the widget to mount before interacting with it.

## Test Authoring Guidelines

Structure integration tests using the `flutter_test` API paradigm. 

- Create a dedicated `integration_test/` directory at the project root.
- Name all test files using the `<name>_test.dart` convention.
- Initialize the binding by calling `IntegrationTestWidgetsFlutterBinding.ensureInitialized();` at the start of `main()`.
- Load the application UI with `await tester.pumpWidget(const App());`. `App` is the root widget in `lib/app/app.dart`.
- If the app uses `get_it` and `injectable`, call the project's DI setup before `pumpWidget` (`configureDependencies()`, or `configureDependencies('<flavor>')` when the project has flavors), and reset it with `await getIt.reset()` in `tearDown` when several tests set it up. When the test must not reach the real backend, push a test scope after the DI setup runs and before anything resolves the service: `getIt.pushNewScope(init: (getIt) => getIt.registerSingleton<NetworkService>(FakeNetworkService()))`. The fake shadows the real registration, and `await getIt.reset()` in `tearDown` removes both. This is the only place where code registers a dependency by hand.
- Trigger frames and wait for animations to complete using `await tester.pumpAndSettle();` after interactions like `tester.tap()`. While a repeating animation is on screen, such as a `CircularProgressIndicator`, `pumpAndSettle` times out; use `pump(duration)` or wait for the finder instead.
- Assert widget visibility using `expect(find.byKey(ValueKey('foo')), findsOneWidget);` or `findsNothing`.
- Scroll to specific off-screen widgets using `await tester.scrollUntilVisible(itemFinder, 500.0, scrollable: listFinder);`.

**Conditional Logic for Legacy `flutter_driver`:**
- If maintaining or migrating legacy `flutter_driver` tests, use `driver.waitFor()`, `driver.waitForAbsent()`, `driver.tap()`, and `driver.scroll()` instead of the `WidgetTester` APIs.

## Execution and Profiling

Execute tests using the `flutter drive` command. Require a host driver script located in `test_driver/integration_test.dart` that calls `integrationDriver()`.

**Conditional Execution Targets:**
- **If testing on Chrome:** Launch `chromedriver --port=4444` in a separate terminal, then run:
  `flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart -d chrome`
- **If testing headless web:** Run with `-d web-server`.
- **If testing on Android (Local):** Run `flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart`.
- **If testing on Firebase Test Lab (Android):** 
  1. Build debug APK: `flutter build apk --debug`
  2. Build test APK: `./gradlew app:assembleAndroidTest`
  3. Upload both APKs to the Firebase Test Lab console.

## Workflow: End-to-End Integration Testing

Copy and follow this checklist to implement and verify integration tests.

- [ ] **Task Progress: Setup**
  - [ ] Add `integration_test`, `flutter_test`, and `flutter_driver` as dev dependencies.
  - [ ] Add `lib/main_driver.dart` that enables the driver extension and then calls `bootstrap`.
  - [ ] Assign `ValueKey`s to target widgets.
- [ ] **Task Progress: Exploration**
  - [ ] Start the app with `flutter run -t lib/main_driver.dart`, then connect with the `dtd` tool.
  - [ ] Map the widget tree with `widget_inspector` command `get_widget_tree`.
  - [ ] Validate interaction paths with `flutter_driver_command` (`tap`, `enter_text`).
- [ ] **Task Progress: Authoring**
  - [ ] Create `integration_test/app_test.dart`.
  - [ ] Write test cases using `WidgetTester` APIs.
  - [ ] Create `test_driver/integration_test.dart` with `integrationDriver()`.
- [ ] **Task Progress: Execution & Feedback Loop**
  - [ ] Run `flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart`.
  - [ ] **Feedback Loop**: Review test output -> If `pumpAndSettle` throws `FlutterError` with "pumpAndSettle timed out", a repeating animation is still running; use `pump(duration)` -> If a widget is not found, add `scrollUntilVisible` -> Re-run the test until it passes.

## Examples

### Standard Integration Test (`integration_test/app_test.dart`)

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/app/app.dart';
import 'package:my_app/core/di/injection.dart';
import 'package:my_app/ui/login/login_page.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('End-to-end test', () {
    testWidgets('a signed-out session opens the login page', (tester) async {
      // Register dependencies when the app uses get_it and injectable.
      // Pass the flavor only when the project has flavors, and await the call
      // when the project's setup is async. This skips bootstrap, so the
      // session is still signed out and the redirect sends the user to /login.
      // A project with no auth flow asserts its home page in lib/ui instead.
      configureDependencies();

      await tester.pumpWidget(const App());
      await tester.pumpAndSettle();

      expect(find.byType(LoginPage), findsOneWidget);
    });
  });
}
```

### Host Driver Script (`test_driver/integration_test.dart`)

```dart
import 'package:integration_test/integration_test_driver.dart';

Future<void> main() => integrationDriver();
```

### Performance Profiling Driver Script (`test_driver/perf_driver.dart`)

Use this driver script if you wrap your test actions in `binding.traceAction()` to capture performance metrics.

```dart
import 'package:flutter_driver/flutter_driver.dart' as driver;
import 'package:integration_test/integration_test_driver.dart';

Future<void> main() {
  return integrationDriver(
    responseDataCallback: (data) async {
      if (data != null) {
        final timeline = driver.Timeline.fromJson(
          data['scrolling_timeline'] as Map<String, dynamic>,
        );

        final summary = driver.TimelineSummary.summarize(timeline);

        await summary.writeTimelineToFile(
          'scrolling_timeline',
          pretty: true,
          includeSummary: true,
        );
      }
    },
  );
}
```
