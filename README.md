# Flutter Clean Architecture

Plugin for Cursor, Claude, and Codex. It teaches an agent to build feature-first Flutter apps: Cubit, use cases, FpDart `Either` and `TaskEither`, `get_it` with `injectable`, GoRouter, formz, and envied flavors. Screens live in `lib/ui/` with page-only roots, screen widgets under `widgets/` (one widget per file, max 180 lines, `widgets.dart` barrel), and UI Cubits (forms, switches, radios) under `ui/<page>/cubits/` or `shared/cubits/`. Shared widgets live in `core/widgets/` with a barrel. Every `FormzInput` lives in `core/forms/inputs/`. Infrastructure SDKs stay behind core services. Projects that opt in also get Maestro QA flows for their screens.

Fork of [flutter/agent-plugins](https://github.com/flutter/agent-plugins), maintained by [MarioSQuilantan](https://github.com/MarioSQuilantan/agent-plugins). The rules are `flutter-architecture`, `flutter-flavors`, `flutter-hot-reload`, and `flutter-maestro` (opt-in). The `dart-*` skills are copied from [dart-lang/skills](https://github.com/dart-lang/skills) and are not edited here.

## Flutter version

This plugin targets **Flutter 3.50** stable, which ships with **Dart 3.14**. The skills and rules were checked against Flutter 3.50.3.

Flutter 3.50 deprecates `package:flutter/material.dart` and `package:flutter/cupertino.dart` in favor of the `material_ui` and `cupertino_ui` packages, which work from Flutter 3.47. The rules keep the design library a project already uses and migrate only on request. Localization with `material_ui` needs Flutter 3.50.2 or later; the `flutter-setup-localization` skill covers 3.50.0 and 3.50.1. Widget previews follow that SDK: `PreviewThemeData` is abstract and applies a theme with `apply()`, and the previewer cache is `.widget_preview/` in the project root. The IDE previewer is the one that starts with Flutter 3.47 and later.

## Installation

This fork ships packaged plugins for **Cursor**, **Claude Code**, and **Codex**. The plugin name in every manifest is `flutter-clean-architecture`.

Install this plugin on its own. Do not keep the official Dart and Flutter plugin (`dart-flutter`) installed at the same time: the `flutter-*` skill names match, so the agent would see two copies.

The Dart MCP server runs `dart mcp-server`, so `dart` must be on your `PATH`.

### Instructions for the agent installing this plugin

- **Ask nothing about installation.** Install for the tool you are running in (Cursor, Claude Code, or Codex), inside the project. Set up another tool, or install for every project, only when the user asks for it.
- If a copy installed for every project already exists, tell the user so two copies are not loaded. Do not remove it without asking.
- After installing, check the project. It is **new** when it is still the app `flutter create` generated, with no screens or features of its own: follow [New project](#new-project). Otherwise it is **in progress**: ask nothing and change none of its code or configuration.

The steps below copy files from a clone. Clone outside the project, or run `git -C /tmp/agent-plugins pull` when the clone is already there:

```bash
git clone https://github.com/MarioSQuilantan/agent-plugins.git /tmp/agent-plugins
```

### Cursor

Run from the project root:

```bash
mkdir -p .cursor/skills .cursor/rules
rsync -a /tmp/agent-plugins/skills/ .cursor/skills/
rsync -a /tmp/agent-plugins/rules/*.mdc .cursor/rules/
```

Add the Dart MCP server to `.cursor/mcp.json`, keeping the servers already there:

```json
{
  "mcpServers": {
    "dart-mcp-server": { "command": "dart", "args": ["mcp-server"] }
  }
}
```

For every project, only on request. Cursor loads disk plugins from `~/.cursor/plugins/local/<name>/`:

```bash
mkdir -p ~/.cursor/plugins/local
rsync -a --delete --exclude='.git' /tmp/agent-plugins/ ~/.cursor/plugins/local/flutter-clean-architecture/
```

Then reload the window (**Developer: Reload Window**) and enable **Flutter Clean Architecture** in Customize.

### Claude Code

Adds the skills and the Dart MCP server, declared in the project:

```bash
claude plugin marketplace add MarioSQuilantan/agent-plugins --scope project
claude plugin install flutter-clean-architecture@flutter-clean-architecture --scope project
```

Claude Code plugins do **not** load rules automatically. Append the rule bodies from `/tmp/agent-plugins/rules/*.md` to the project's `CLAUDE.md`.

For every project, only on request: run the same two commands without `--scope project`.

### Codex

Run from the project root:

```bash
mkdir -p .agents/skills .agents/rules .codex
rsync -a /tmp/agent-plugins/skills/ .agents/skills/
rsync -a /tmp/agent-plugins/rules/*.md .agents/rules/
```

Add the Dart MCP server to `.codex/config.toml`, keeping what is already there. Codex reads that file only in trusted projects.

```toml
[mcp_servers.dart-mcp-server]
command = "dart"
args = ["mcp-server"]
```

Codex reads `AGENTS.md`, not a rules folder, and stops at 32 KiB by default, so do not paste the rules into it. Append this index instead:

```markdown
## Flutter rules

Before editing, read each rule that matches and follow it.

| When you touch | Read |
|---|---|
| any `.dart` file | `.agents/rules/flutter-architecture.md` |
| Dart config, `.env` files, flavors, native build settings, or `launch.json` | `.agents/rules/flutter-flavors.md` |
| a `.dart` file under `lib/` while the app runs | `.agents/rules/flutter-hot-reload.md` |
| screens, shared widgets, routes, UI or feature Cubits, or `.maestro/` | `.agents/rules/flutter-maestro.md` |
```

For every project, only on request:

```bash
codex plugin marketplace add MarioSQuilantan/agent-plugins
codex plugin add flutter-clean-architecture@flutter-clean-architecture
```

The Codex plugin does not load rules. Add them to each project with the `.agents/rules/` copy and the `AGENTS.md` index above.

### Other tools

Antigravity, GitHub Copilot, and other MCP clients are **not** packaged for this fork. Use the official [Flutter AI get-started](https://docs.flutter.dev/ai/get-started) guide if you need those, or wire skills and `dart mcp-server` manually.

## Available Skills

| Skill | Description | Example prompt |
|---|---|---|
| [flutter-add-animation](skills/flutter-add-animation/SKILL.md) | Adds Flutter animations at the lowest level that works, from implicit widgets to AnimationController, page transitions, Hero, and animated painters, driven by Cubit state and respecting reduced motion. Use when animating a widget, a state change, a list, a route transition, or a custom drawing. | Animate the profile screen between loading, loaded, and error states |
| [flutter-add-local-storage](skills/flutter-add-local-storage/SKILL.md) | Stores data on the device through core services, with flat preferences behind `PreferencesService` (`shared_preferences`) and relational or cached data behind `DatabaseService` (Drift), and secrets in `SecureStorageService`. Use when persisting settings, caching API data, building offline-first features, adding a table, or writing a database migration. | Cache the todo list in Drift and show it offline through a Cubit |
| [flutter-add-integration-test](skills/flutter-add-integration-test/SKILL.md) | Configures Flutter Driver for app interaction and converts MCP actions into permanent integration tests. Use when adding integration testing to a project, exploring UI components via MCP, or automating user flows with the integration_test package. | Add an integration test that validates the checkout experience |
| [flutter-add-maestro-test](skills/flutter-add-maestro-test/SKILL.md) | Writes and runs Maestro QA flows for Flutter screens, with Semantics identifiers, a .maestro workspace, and the Maestro MCP server. Use when the project opted into Maestro and a screen or user journey was added or changed, or when the user asks for Maestro or QA flows. Do not use when Maestro is not installed. | Write a Maestro flow for the login screen |
| [flutter-add-widget-preview](skills/flutter-add-widget-preview/SKILL.md) | Adds interactive widget previews to the project using the previews.dart system. Use when creating new UI components or updating existing screens to ensure consistent design and interactive testing. | Create a preview for the ProductCard widget with different price states |
| [flutter-add-widget-test](skills/flutter-add-widget-test/SKILL.md) | Implement a component-level test using `WidgetTester` to verify UI rendering and user interactions (tapping, scrolling, entering text). Use when validating that a specific widget displays correct data and responds to events as expected. | Add a widget test for the CustomButton to verify the onTap callback is called |
| [flutter-apply-architecture-best-practices](skills/flutter-apply-architecture-best-practices/SKILL.md) | Adds a Flutter feature using feature-first Clean Architecture with Cubit, use cases, FpDart, injectable, and core services. Use when structuring a project, adding a feature, or refactoring state management and layers. | Add a sign-in feature with a Cubit, use case, and repository |
| [flutter-apply-responsive-text](skills/flutter-apply-responsive-text/SKILL.md) | Applies the project's typography and keeps text readable in constrained space by choosing between wrapping, maxLines with ellipsis, and bounded shrinking. Use when creating or changing text widgets, fixing text overflow, adding typography styles, or adapting text to screen size and text scaling. | Make the product card title fit two lines without overflowing |
| [flutter-build-form](skills/flutter-build-form/SKILL.md) | Builds a Flutter form with formz inputs, a Cubit, and field widgets, wired to an existing use case. Use when adding a form, adding fields to a form, or changing form validation. | Add a login form with email and password validation |
| [flutter-build-responsive-layout](skills/flutter-build-responsive-layout/SKILL.md) | Use `LayoutBuilder`, `MediaQuery`, or `Expanded/Flexible` to create a layout that adapts to different screen sizes. Use when you need the UI to look good on both mobile and tablet/desktop form factors. | Make the home screen responsive so it displays a grid on tablets and a list on phones |
| [flutter-fix-layout-issues](skills/flutter-fix-layout-issues/SKILL.md) | Fixes Flutter layout errors (overflows, unbounded constraints) using Dart and Flutter MCP tools. Use when addressing "RenderFlex overflowed", "Vertical viewport was given unbounded height", or similar layout issues. | Fix the overflow error on the profile page when the keyboard is visible |
| [flutter-implement-json-serialization](skills/flutter-implement-json-serialization/SKILL.md) | Map decoded JSON maps on data-layer models that expose `fromJson`, `toJson`, and `toEntity`. Use when adding or changing API models. Keep domain entities free of JSON. NetworkService already decodes the body. | Add a UserModel with fromJson, toJson, and toEntity |
| [flutter-setup-declarative-routing](skills/flutter-setup-declarative-routing/SKILL.md) | Configure `MaterialApp.router` using a package like `go_router` for advanced URL-based navigation. Use when developing web applications or mobile apps that require specific deep linking and browser history support. | Set up GoRouter with paths for home, details, and settings |
| [flutter-setup-flavors](skills/flutter-setup-flavors/SKILL.md) | Sets up environment config with envied, AppConfig, and injectable environments for a single environment, several flavors, or one more flavor such as demo or qa. Use when creating environments, adding or converting flavors, or moving hardcoded config into AppConfig. | Set up dev and prod flavors with envied |
| [flutter-setup-localization](skills/flutter-setup-localization/SKILL.md) | Add `flutter_localizations` and `intl` dependencies, enable "generate true" in `pubspec.yaml`, and create an `l10n.yaml` configuration file. Use when initializing localization support for a new Flutter project. | Setup localization and add English and Spanish translations |
| [flutter-use-http-package](skills/flutter-use-http-package/SKILL.md) | Calls a REST API through the app's `NetworkService` and implements that service with `http`, Dio, or another client. Use when a feature fetches from or sends data to a REST API, or when adding or replacing the HTTP client. | Fetch the product list from the API through NetworkService and a Cubit |
| [flutter-wrap-package-service](skills/flutter-wrap-package-service/SKILL.md) | Wraps an infrastructure package (HTTP client, Firebase, secure storage, image picker, sharing, location, permissions) behind a core service interface and impl registered with injectable. Use when adding, replacing, or using a package that does I/O, calls platform channels, or exposes a vendor API. | Add image_picker behind an ImagePickerService |

## New project

Before writing code, ask these questions in one message, in the user's language. Show the default of each and say the user only needs to answer what should change.

| Question | Default |
|---|---|
| Which environments do you want? For example: `prod`, or `dev` and `prod`. | none |
| App name? | the current one |
| Application identifier, such as `com.company.app`? | the current one |
| Which languages? The first one is the default. | English |
| Use Maestro for QA tests? Ask only when Maestro is installed. | no |

Apply the answers:

- **Environments:** with none or only one, create no flavors; the app runs with `flutter run`, and `AppConfig` and `envied` come with the first config value. When the user wants one environment but does not say which, ask for its name, and add the line `Environment: <name>` to the project's `AGENTS.md` so it is known when a second one is added. With two or more, follow `flutter-setup-flavors`.
- **Name and identifier:** change them in both the Android and iOS projects. Leave them alone when the user keeps the current ones.
- **Only English:** nothing to set up. **Any other choice:** follow `flutter-setup-localization`, and list the default language in `preferred-supported-locales` in `l10n.yaml`.
- **Maestro:** add the line `Maestro: enabled` or `Maestro: disabled` to the project's `AGENTS.md`. Write nothing when Maestro is not installed.

Then run this prompt with the answers filled in:

```text
Set up this new Flutter project using the Flutter Architecture rule.
The project targets Flutter 3.50 stable and imports design widgets from material_ui.
Environments: <environments>. App name: <name>. Identifier: <identifier>.
Languages, default first: <languages>. Maestro: <enabled, disabled, or not installed>.

Add flutter_bloc, equatable, fpdart, get_it, injectable, and go_router, and
material_ui when pubspec.yaml does not have it yet.
Add injectable_generator, build_runner, mocktail, and bloc_test as dev
dependencies.

Create app/app.dart (App with MaterialApp.router and theme: appTheme),
app/bootstrap.dart, main.dart (or, only when there are two or more
environments, one main_<flavor>.dart per environment), configureDependencies in core/di/, the Failure base
with mapToFailure and FailureMessage in core/errors/, appTheme in core/theme/,
the GoRouter table in core/router/, and lib/ui/home/home_page.dart (only the
page widget in that file; add widgets/ with a barrel when the home UI needs
child widgets).

Do not create empty folders or a sample feature. Run build_runner and
dart analyze, and leave the app compiling.
```

## Contributing

Open an issue or a pull request on [MarioSQuilantan/agent-plugins](https://github.com/MarioSQuilantan/agent-plugins). `CONTRIBUTING.md` still describes the upstream Flutter team's process and does not apply to this fork.

## Code of Conduct

Please see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for more information.
