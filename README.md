# Flutter Clean Architecture

Plugin for Cursor, Claude, and Codex. It teaches an agent to build feature-first Flutter apps: Cubit, use cases, FpDart `Either` and `TaskEither`, `get_it` with `injectable`, GoRouter, formz, and envied flavors. Screens live in `lib/ui/` with page-only roots, screen widgets under `widgets/` (one widget per file, max 180 lines, `widgets.dart` barrel), and UI Cubits (forms, switches, radios) under `ui/<page>/cubits/` or `shared/cubits/`. Shared widgets live in `core/widgets/` with a barrel. Every `FormzInput` lives in `core/forms/inputs/`. Infrastructure SDKs stay behind core services.

Fork of [flutter/agent-plugins](https://github.com/flutter/agent-plugins), maintained by [MarioSQuilantan](https://github.com/MarioSQuilantan/agent-plugins). The rules are `flutter-architecture`, `flutter-flavors`, and `flutter-hot-reload`. The `dart-*` skills are copied from [dart-lang/skills](https://github.com/dart-lang/skills) and are not edited here.

## Flutter version

This plugin targets **Flutter 3.47** stable, which ships with **Dart 3.13**. The skills and rules were checked against Flutter 3.47.9. Widget previews follow that SDK: `PreviewThemeData` is abstract and applies a theme with `apply()`, and the previewer cache is `.widget_preview/` in the project root. The IDE previewer is the one that starts with Flutter 3.47.

## Installation

This fork ships packaged plugins for **Cursor**, **Claude Code**, and **Codex**. The plugin name in every manifest is `flutter-clean-architecture`.

Install this plugin on its own. Do not keep the official Dart and Flutter plugin (`dart-flutter`) installed at the same time: the `flutter-*` skill names match, so the agent would see two copies.

The Dart MCP server runs `dart mcp-server`, so `dart` must be on your `PATH`.

**Ask first.** Before installing, ask which tools to set up (Cursor, Claude Code, Codex, or more than one). Do not install until the user chooses. For Cursor only, also ask **project** vs **local (user)** scope; do not default to local.

### Claude Code

Adds skills and the Dart MCP server from this repo's marketplace:

```bash
claude plugin marketplace add MarioSQuilantan/agent-plugins
claude plugin install flutter-clean-architecture@flutter-clean-architecture
claude plugin marketplace list
```

Claude Code plugins do **not** load rules automatically. Copy the rule bodies you want from `rules/*.md` into the project's `CLAUDE.md` (or append them there).

### Codex

```bash
codex plugin marketplace add MarioSQuilantan/agent-plugins
codex plugin add flutter-clean-architecture@flutter-clean-architecture
codex plugin list
```

Codex plugins also skip rules. Copy `rules/*.md` into the project's `.agent/rules/` directory, or append them to `CODEX.md`.

### Cursor

Clone once when you need a disk copy:

```bash
git clone https://github.com/MarioSQuilantan/agent-plugins.git
```

| Scope | Who it affects | When to use it |
|---|---|---|
| **Project** | Only the current workspace | One app, or a worktree that should own the skills and rules |
| **Local (user)** | Every workspace on this machine | You want the plugin available in all Cursor projects |

#### Project scope

Copy the skills and rules into the Flutter app (or worktree) root. Replace `<project-root>` with that directory:

```bash
mkdir -p <project-root>/.cursor/skills <project-root>/.cursor/rules
rsync -a --delete agent-plugins/skills/ <project-root>/.cursor/skills/
rsync -a agent-plugins/rules/*.mdc <project-root>/.cursor/rules/
```

Project scope does **not** use `~/.cursor/plugins/local/`. If a local copy of this plugin is already there, remove or disable it so Cursor does not load two copies.

#### Local (user) scope

Cursor loads disk plugins from `~/.cursor/plugins/local/<name>/`:

```bash
mkdir -p ~/.cursor/plugins/local
rsync -a --delete --exclude='.git' agent-plugins/ ~/.cursor/plugins/local/flutter-clean-architecture/
```

Then reload the window (**Developer: Reload Window**) and enable **Flutter Clean Architecture** in Customize. Filter by user or workspace to confirm the scope.

### Other tools

Antigravity, GitHub Copilot, and other MCP clients are **not** packaged for this fork. Use the official [Flutter AI get-started](https://docs.flutter.dev/ai/get-started) guide if you need those, or wire skills and `dart mcp-server` manually.

## Available Skills

| Skill | Description | Example prompt |
|---|---|---|
| [flutter-add-animation](skills/flutter-add-animation/SKILL.md) | Adds Flutter animations at the lowest level that works, from implicit widgets to AnimationController, page transitions, Hero, and animated painters, driven by Cubit state and respecting reduced motion. Use when animating a widget, a state change, a list, a route transition, or a custom drawing. | Animate the profile screen between loading, loaded, and error states |
| [flutter-add-local-storage](skills/flutter-add-local-storage/SKILL.md) | Stores data on the device through core services, with flat preferences behind `PreferencesService` (`shared_preferences`) and relational or cached data behind `DatabaseService` (Drift), and secrets in `SecureStorageService`. Use when persisting settings, caching API data, building offline-first features, adding a table, or writing a database migration. | Cache the todo list in Drift and show it offline through a Cubit |
| [flutter-add-integration-test](skills/flutter-add-integration-test/SKILL.md) | Configures Flutter Driver for app interaction and converts MCP actions into permanent integration tests. Use when adding integration testing to a project, exploring UI components via MCP, or automating user flows with the integration_test package. | Add an integration test that validates the checkout experience |
| [flutter-add-widget-preview](skills/flutter-add-widget-preview/SKILL.md) | Adds interactive widget previews to the project using the previews.dart system. Use when creating new UI components or updating existing screens to ensure consistent design and interactive testing. | Create a preview for the ProductCard widget with different price states |
| [flutter-add-widget-test](skills/flutter-add-widget-test/SKILL.md) | Implement a component-level test using `WidgetTester` to verify UI rendering and user interactions (tapping, scrolling, entering text). Use when validating that a specific widget displays correct data and responds to events as expected. | Add a widget test for the CustomButton to verify the onTap callback is called |
| [flutter-apply-architecture-best-practices](skills/flutter-apply-architecture-best-practices/SKILL.md) | Adds a Flutter feature using feature-first Clean Architecture with Cubit, use cases, FpDart, injectable, and core services. Use when structuring a project, adding a feature, or refactoring state management and layers. | Add a sign-in feature with a Cubit, use case, and repository |
| [flutter-apply-responsive-text](skills/flutter-apply-responsive-text/SKILL.md) | Applies the project's typography and keeps text readable in constrained space by choosing between wrapping, maxLines with ellipsis, and bounded shrinking. Use when creating or changing text widgets, fixing text overflow, adding typography styles, or adapting text to screen size and text scaling. | Make the product card title fit two lines without overflowing |
| [flutter-build-form](skills/flutter-build-form/SKILL.md) | Builds a Flutter form with formz inputs, a Cubit, and field widgets, wired to an existing use case. Use when adding a form, adding fields to a form, or changing form validation. | Add a login form with email and password validation |
| [flutter-build-responsive-layout](skills/flutter-build-responsive-layout/SKILL.md) | Use `LayoutBuilder`, `MediaQuery`, or `Expanded/Flexible` to create a layout that adapts to different screen sizes. Use when you need the UI to look good on both mobile and tablet/desktop form factors. | Make the home screen responsive so it displays a grid on tablets and a list on phones |
| [flutter-fix-layout-issues](skills/flutter-fix-layout-issues/SKILL.md) | Fixes Flutter layout errors (overflows, unbounded constraints) using Dart and Flutter MCP tools. Use when addressing "RenderFlex overflowed", "Vertical viewport was given unbounded height", or similar layout issues. | Fix the overflow error on the profile page when the keyboard is visible |
| [flutter-implement-json-serialization](skills/flutter-implement-json-serialization/SKILL.md) | Map decoded JSON maps on data-layer models that expose `fromJson`, `toJson`, and `toEntity`. Use when adding or changing API models. Keep domain entities free of JSON. NetworkService already decodes the body. | Add a UserModel with fromJson, toJson, and toEntity |
| [flutter-setup-declarative-routing](skills/flutter-setup-declarative-routing/SKILL.md) | Configure `MaterialApp.router` using a package like `go_router` for advanced URL-based navigation. Use when developing web applications or mobile apps that require specific deep linking and browser history support. | Set up GoRouter with paths for home, details, and settings |
| [flutter-setup-flavors](skills/flutter-setup-flavors/SKILL.md) | Sets up environment config with envied, AppConfig, and injectable environments for a single environment, several flavors, or one more flavor such as demo or qa. Use when creating environments, adding or converting flavors, or moving hardcoded config into AppConfig. | Set up dev, pre, and prod flavors with envied |
| [flutter-setup-localization](skills/flutter-setup-localization/SKILL.md) | Add `flutter_localizations` and `intl` dependencies, enable "generate true" in `pubspec.yaml`, and create an `l10n.yaml` configuration file. Use when initializing localization support for a new Flutter project. | Setup localization and add English and Spanish translations |
| [flutter-use-http-package](skills/flutter-use-http-package/SKILL.md) | Calls a REST API through the app's `NetworkService` and implements that service with `http`, Dio, or another client. Use when a feature fetches from or sends data to a REST API, or when adding or replacing the HTTP client. | Fetch the product list from the API through NetworkService and a Cubit |
| [flutter-wrap-package-service](skills/flutter-wrap-package-service/SKILL.md) | Wraps an infrastructure package (HTTP client, Firebase, secure storage, image picker, sharing, location, permissions) behind a core service interface and impl registered with injectable. Use when adding, replacing, or using a package that does I/O, calls platform channels, or exposes a vendor API. | Add image_picker behind an ImagePickerService |

## New project

Paste this into a freshly created Flutter app. It adds only the files the app needs to compile. `formz`, `envied`, and `http` are added later, with the first form, flavor, or API call.

```text
Set up this new Flutter project using the Flutter Architecture rule.
The project targets Flutter 3.47 stable.

Add flutter_bloc, equatable, fpdart, get_it, injectable, and go_router.
Add injectable_generator, build_runner, mocktail, and bloc_test as dev
dependencies.

Create app/app.dart (App with MaterialApp.router and theme: appTheme),
app/bootstrap.dart, main.dart, configureDependencies in core/di/, the Failure
base with mapToFailure and FailureMessage in core/errors/, appTheme in
core/theme/, the GoRouter table in core/router/, and lib/ui/home/home_page.dart
(only the page widget in that file; add widgets/ with a barrel when the home
UI needs child widgets). Use one environment and no flavors.

Do not create empty folders or a sample feature. Run build_runner and
dart analyze, and leave the app compiling.
```

To start with flavors, add: `Set up dev, pre, and prod flavors with envied.`

## Contributing

Open an issue or a pull request on [MarioSQuilantan/agent-plugins](https://github.com/MarioSQuilantan/agent-plugins). `CONTRIBUTING.md` still describes the upstream Flutter team's process and does not apply to this fork.

## Code of Conduct

Please see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for more information.
