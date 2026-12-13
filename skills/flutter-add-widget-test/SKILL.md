---
name: flutter-add-widget-test
description: Implement a component-level test using `WidgetTester` to verify UI rendering and user interactions (tapping, scrolling, entering text). Use when validating that a specific widget displays correct data and responds to events as expected.
metadata:
  model: models/gemini-3.1-pro-preview
  last_modified: Sun, 25 Oct 2026 22:50:00 GMT
---
# Writing Flutter Widget Tests

## Contents
- [Setup & Configuration](#setup--configuration)
- [Core Components](#core-components)
- [Workflow: Implementing a Widget Test](#workflow-implementing-a-widget-test)
- [Interaction & State Management](#interaction--state-management)
- [Testing Cubit-backed UI](#testing-cubit-backed-ui)
- [Examples](#examples)

## Setup & Configuration

Ensure the testing environment is properly configured before authoring widget tests.

1. Add the `flutter_test` dependency to the `dev_dependencies` section of `pubspec.yaml`.
2. Place all test files in the `test/` directory at the root of the project.
3. Suffix all test file names with `_test.dart` (e.g., `widget_test.dart`).

## Core Components

Utilize the following `flutter_test` components to interact with and validate the widget tree:

*   **`WidgetTester`**: The primary interface for building and interacting with widgets in the test environment. Provided automatically by the `testWidgets()` function.
*   **`Finder`**: Locates widgets in the test environment (e.g., `find.text('Submit')`, `find.byType(TextField)`, `find.byKey(Key('submit_btn'))`).
*   **`Matcher`**: Verifies the presence or state of widgets located by a `Finder` (e.g., `findsOneWidget`, `findsNothing`, `findsNWidgets(2)`, `matchesGoldenFile`).

## Workflow: Implementing a Widget Test

Copy the following checklist to track progress when implementing a new widget test.

### Task Progress
- [ ] **Step 1: Define the test.** Use `testWidgets('description', (WidgetTester tester) async { ... })`.
- [ ] **Step 2: Build the widget.** Call `await tester.pumpWidget(MyWidget())` to render the UI. Wrap the widget in a `MaterialApp` or `Directionality` widget if it requires inherited directional or theme data.
- [ ] **Step 3: Locate elements.** Instantiate `Finder` objects for the target widgets.
- [ ] **Step 4: Verify initial state.** Use `expect(finder, matcher)` to validate the initial render.
- [ ] **Step 5: Simulate interactions.** Execute gestures or inputs (e.g., `await tester.tap(buttonFinder)`).
- [ ] **Step 6: Rebuild the tree.** Call `await tester.pump()` or `await tester.pumpAndSettle()` to process state changes.
- [ ] **Step 7: Verify updated state.** Use `expect()` to validate the UI after the interaction.
- [ ] **Step 8: Run and validate.** Execute `flutter test test/your_test_file_test.dart`.
- [ ] **Step 9: Feedback Loop.** Review test output -> identify failing matchers -> adjust widget logic or test assertions -> re-run until passing.

## Interaction & State Management

Apply the following conditional logic based on the type of interaction or state change being tested:

*   **If testing static rendering:** Call `await tester.pumpWidget()` once, then immediately run `expect()` assertions.
*   **If testing standard state changes (e.g., button taps):** 
    1. Call `await tester.tap(finder)`.
    2. Call `await tester.pump()` to trigger a single frame rebuild.
*   **If testing animations, transitions, or asynchronous UI updates:** 
    1. Trigger the action (e.g., `await tester.drag(finder, Offset(500, 0))`).
    2. Call `await tester.pumpAndSettle()` to pump frames until the animation completes. For a finite animation only: while a repeating animation (a progress indicator, a pulse) is on screen, `pumpAndSettle` times out, so use `pump(duration)`.
*   **If testing text input:** Call `await tester.enterText(textFieldFinder, 'Input string')`.
*   **If testing items in a dynamic or long list:** Call `await tester.scrollUntilVisible(itemFinder, 500.0, scrollable: listFinder)` to ensure the target widget is rendered before interacting with it.

## Testing Cubit-backed UI

In a project that follows the Flutter Architecture rule, feature and UI control state live in a Cubit, not in `setState`:

*   **Views and field widgets:** Pump them with plain values and callbacks. No Cubit, no `getIt`. One widget class per file under `ui/<screen>/widgets/` (or `core/widgets/`).
*   **Widgets that read a Cubit (a form):** Build the real Cubit with a mocked use case, provide it with `BlocProvider.value`, and close it in `addTearDown`. Form Cubits live under `ui/<screen>/cubits/` (or `shared/cubits/`). Use the project's mock library, or `mocktail` when there is none.
*   Do not resolve `getIt` or call `configureDependencies()` in a widget test.
*   Pump with `MaterialApp(theme: appTheme)` from `core/theme/`, so text sizes and overflow match the app.
*   `pumpAndSettle` throws "pumpAndSettle timed out" while a repeating animation runs (a loading indicator, a pulse). Use `pump(duration)` there, as in `flutter-add-animation`.

```dart
class MockSignInUseCase extends Mock implements SignInUseCase {}

void main() {
  setUpAll(() {
    registerFallbackValue(const SignInParams(email: '', password: ''));
  });

  testWidgets('EmailField shows its error', (tester) async {
    await tester.pumpWidget(
      MaterialApp(
        theme: appTheme,
        home: Scaffold(
          body: EmailField(onChanged: (_) {}, errorText: 'Invalid email'),
        ),
      ),
    );

    expect(find.text('Invalid email'), findsOneWidget);
  });

  testWidgets('LoginForm submits valid credentials', (tester) async {
    const user = User(id: 1, name: 'Ana', email: 'ana@example.com');
    final signInUseCase = MockSignInUseCase();
    when(() => signInUseCase(any())).thenReturn(TaskEither.right(user));
    final cubit = LoginCubit(signInUseCase);
    addTearDown(cubit.close);

    await tester.pumpWidget(
      MaterialApp(
        theme: appTheme,
        home: Scaffold(
          body: BlocProvider.value(value: cubit, child: const LoginForm()),
        ),
      ),
    );
    await tester.enterText(find.byType(TextFormField).first, 'ana@example.com');
    await tester.enterText(find.byType(TextFormField).last, 'secret123');
    await tester.tap(find.byType(ElevatedButton));
    await tester.pumpAndSettle();

    expect(cubit.state.status, FormzSubmissionStatus.success);
  });
}
```

## Examples

The `TodoList` example keeps its state in `setState` only to show the `WidgetTester` API. Real feature and UI control code keeps that state in a Cubit under `presentation/cubit/` or `ui/<screen>/cubits/`, with one widget per file under `widgets/`.

### High-Fidelity Widget Test Implementation

**Target Widget (`lib/ui/todos/widgets/todo_list.dart` — illustrative API sample only):**
```dart
import 'package:flutter/material.dart';

class TodoList extends StatefulWidget {
  const TodoList({super.key});

  @override
  State<TodoList> createState() => _TodoListState();
}

class _TodoListState extends State<TodoList> {
  final todos = <String>[];
  final controller = TextEditingController();

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          TextField(controller: controller),
          Expanded(
            child: ListView.builder(
              itemCount: todos.length,
              itemBuilder: (context, index) {
                final todo = todos[index];
                return Dismissible(
                  key: Key('$todo$index'),
                  onDismissed: (_) => setState(() => todos.removeAt(index)),
                  child: ListTile(title: Text(todo)),
                );
              },
            ),
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            todos.add(controller.text);
            controller.clear();
          });
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**Test Implementation (`test/todo_list_test.dart`):**
```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/core/theme/app_theme.dart';
import 'package:my_app/ui/todos/widgets/todo_list.dart';

void main() {
  testWidgets('Add and remove a todo item', (WidgetTester tester) async {
    await tester.pumpWidget(
      MaterialApp(theme: appTheme, home: const TodoList()),
    );

    // 2. Verify initial state
    expect(find.byType(ListTile), findsNothing);

    // 3. Enter text into the TextField
    await tester.enterText(find.byType(TextField), 'Buy groceries');

    // 4. Tap the add button
    await tester.tap(find.byType(FloatingActionButton));

    // 5. Rebuild the widget to reflect the new state
    await tester.pump();

    // 6. Verify the item was added
    expect(find.text('Buy groceries'), findsOneWidget);

    // 7. Swipe the item to dismiss it
    await tester.drag(find.byType(Dismissible), const Offset(500, 0));

    // 8. Build the widget until the dismiss animation ends
    await tester.pumpAndSettle();

    // 9. Verify the item was removed
    expect(find.text('Buy groceries'), findsNothing);
  });
}
```
