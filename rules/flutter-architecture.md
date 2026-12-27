---
description: "Feature-first Clean Architecture for Flutter: Cubit, use cases, FpDart, injectable, and core services that hide every infrastructure SDK."
trigger: glob
globs: "**/*.dart"
---

# Flutter Architecture

This rule is the constraint. The skill `flutter-apply-architecture-best-practices` is the workflow for a new feature, `flutter-wrap-package-service` is the workflow for adding an infrastructure package, `flutter-build-form` is the workflow for a form, `flutter-apply-responsive-text` is the workflow for typography and text that must fit, `flutter-add-animation` is the workflow for animations, and `flutter-add-local-storage` is the workflow for preferences and the local database. All of them follow this rule. Do not introduce `ChangeNotifier`, `ViewModel`, or `ListenableBuilder` for feature state, or a root layout of `lib/data` and `lib/domain`. Screens live in `lib/ui/`; business code stays in `features/`.

Feature state is a Cubit. A business rule goes through a use case. A call that can fail returns `Either` or `TaskEither`; a watch returns a `Stream`, and a saved value that cannot fail may be a getter. A Cubit may call the repository when the operation only forwards that call. Infrastructure SDKs sit behind core services. Dependencies are constructor-injected with `get_it` and `injectable`. Navigation is GoRouter. Forms use `formz`; add it only when the project gets its first form.

Before editing, read the nearest feature and copy its folders, names, imports, annotations, and result type. If that code contradicts this rule (for example a `Bloc` with events, or an SDK imported in a datasource), new code follows this rule and the old code stays as it is unless the request asks to change it.

Make the smallest change that satisfies the request. Do not refactor unrelated code. Do not add a dependency that duplicates one already in `pubspec.yaml`. Do not hand-edit generated files (`*.g.dart`, `*.freezed.dart`, `*.config.dart`). After the change, run format, `dart analyze`, and the relevant tests when they exist, and say which commands ran.

## Project structure

```text
lib/
├── app/
├── core/
│   ├── config/
│   ├── di/
│   ├── errors/
│   ├── forms/
│   ├── router/
│   ├── services/
│   │   └── capability_name/
│   ├── theme/
│   └── widgets/
├── features/
│   └── feature_name/
│       ├── data/
│       │   ├── datasources/
│       │   ├── models/
│       │   ├── repositories/
│       │   └── requests/
│       ├── domain/
│       │   ├── entities/
│       │   ├── failures/
│       │   ├── repositories/
│       │   └── use_cases/
│       └── presentation/
│           └── cubit/
│               └── cubit_name/
├── shared/
│   └── cubits/
└── ui/
    └── screen_name/
        ├── cubits/
        └── widgets/
```

Create a directory only when a file is about to live there. Do not scaffold empty layers.

- `domain/entities`: business objects. No JSON, no Flutter, no HTTP types.
- `domain/failures`: failures only this feature produces (`EmailNotVerifiedFailure`), extending the core `Failure`. Skip this folder when the feature has none.
- `domain/repositories`: abstract contracts. No implementations.
- `domain/use_cases`: one class per business operation, named `<Operation>UseCase` in `<operation>_use_case.dart` (`SignInUseCase` in `sign_in_use_case.dart`).
- `data/models`: response DTOs and `toEntity()`. JSON stays here.
- `data/requests`: outbound bodies and query objects. Skip this folder when the feature sends no request-specific type.
- `data/datasources`: the feature's remote or local calls through core services. Skip a second datasource when one already covers the source.
- `data/repositories`: implementations of the domain contract.
- `presentation/cubit/<name>`: one folder per feature Cubit with `<name>_cubit.dart` and `<name>_state.dart` (`session/session_cubit.dart`, `profile/profile_cubit.dart`). Feature Cubits own domain-facing screen state (load, watch session, submit a business action without form fields). No event classes. A Cubit is not a screen. Do not place several Cubits as loose files under `presentation/cubit/`. Do not put form, switch, radio, toggle, or other widget-interaction Cubits here.
- `ui/<screen>`: the page at the screen root (`<screen>_page.dart`). Widgets only that screen uses live under `ui/<screen>/widgets/`, with a barrel `widgets.dart` that exports them. UI Cubits only that screen uses live under `ui/<screen>/cubits/`, with a barrel `cubits.dart` that exports them. The page imports those barrels. A page is not a feature. It may import feature Cubits, entities, and use cases, and it holds no business rule in the widget tree.
- `shared/cubits`: a UI Cubit used by a second page (shared form filters, a theme toggle, a shared switch/radio group). Same one-folder-per-Cubit layout and a `cubits.dart` barrel. Move a page Cubit here when a second page needs it. `shared/` is not for domain or infrastructure; those stay in `features/` and `core/`.
- `app`: the root widget, which registers the theme, localizations, and `routerConfig` from `core/router/`, and the bootstrap shared by entry points. Do not put the GoRouter table in `app/`.
- `core/config`: `AppConfig` and its per-flavor implementations (base URL, timeouts, public keys), as described in the Flutter Flavors rule.
- `core/di`: the injection setup and the `@module` classes that register SDK instances.
- `core/errors`: app exceptions, the `abstract` (not `sealed`) `Failure` base so features can extend it, the shared `Failure` types, the exception-to-`Failure` helper, and the `Failure`-to-message extension.
- `core/forms/inputs`: every `FormzInput` (`Email`, `Password`, `Phone`) and its error-message extension. An input is rarely used by only one feature, so it is never created inside a feature.
- `core/router`: the GoRouter table, redirects, and the `Listenable` adapter over Cubit streams. It imports pages from `lib/ui/` and may import app-wide Cubits needed for redirects. It does not import feature datasources, repositories, or use cases. Other `core/` code never imports a feature, `lib/ui/`, or `lib/shared/`. A feature never imports `lib/ui/`, `lib/shared/`, or `core/widgets/`.
- `core/services/<capability>`: every core service, one folder each (`network/`, `secure_storage/`, `preferences/`, `database/`, `analytics/`, `permissions/`). The folder holds the interface, the impl, and the types only that service uses: `SessionEvents`, which reports an expired session, in `network/`; `StorageKeys` in `secure_storage/`; `PreferenceKeys` in `preferences/`; and the Drift `AppDatabase`, its tables, and `DbTables` in `database/`. A new service always goes here; there is no `core/network/` or `core/storage/`. Only the impl knows the SDK, except Drift: `AppDatabase` and its tables also import `package:drift`.
- `core/theme`: `ThemeData`, the text theme and its short-name extension, colors, and shared text helpers. Widgets read styles from here and never hardcode a font size, weight, or color.
- `core/widgets`: a widget used by a second page or by another widget. It receives state and callbacks and does not import a feature. The page in `lib/ui/` connects it to the Cubit.

Put code in `core/` only when two features already need it, except core services, the router, the theme, and form inputs, which always live in `core/`. Move a widget to `core/widgets/` when a second page or another widget needs it. Move a UI Cubit to `shared/cubits/` when a second page needs it.

## Infrastructure packages

An infrastructure SDK is a package that does I/O, calls platform channels, or exposes a vendor API: HTTP clients (`http`, `dio`), Firebase, `flutter_secure_storage`, `shared_preferences`, `drift`, `image_picker`, `share_plus`, `geolocator`, `permission_handler`, and similar.

Import an infrastructure SDK only in the impl of its core service (`*_service_impl.dart`) and in the `@module` under `core/di/` that registers it. Features, Cubits, widgets, and domain depend on the service interface. Never create an SDK instance inline (`Dio()`, `FirebaseAuth.instance`, `ImagePicker()`) anywhere else. Drift also generates schema code, so `AppDatabase` and its tables import `package:drift` too. Nothing else in `lib/` does, and features reach the database only through `DatabaseService`. A test of that service may import `package:drift` to open an in-memory database.

The service interface uses app types only. SDK types (`Dio`, `Response`, `DocumentSnapshot`, `XFile`) and SDK exceptions (`DioException`, `ClientException`, `FirebaseException`) do not cross it. The impl translates SDK errors into app exceptions from `core/errors/`.

Name the service after the capability (`NetworkService`, `SecureStorageService`), not the package, unless sibling services use package names. Expose only the methods the app uses. Reuse an existing service for an SDK; never write a second wrapper.

Architecture and pure-Dart utility packages are imported where their layer allows them: `flutter_bloc` and `go_router` in `lib/ui/`, `lib/shared/`, presentation, and `core/router/`; `formz` in `core/forms/`, UI Cubits under `lib/ui/` and `lib/shared/`, and `lib/ui/` widgets; `envied` only in `core/config/`; `auto_size_text` only in `core/theme/`; `fpdart`, `equatable`, `meta`, and `collection` in any layer; `injectable` annotations on any injectable class; `freezed_annotation` and `json_annotation` where those generators are already used.

Import design widgets from the library the project already uses. Flutter 3.47 added `package:material_ui` and `package:cupertino_ui`, Flutter 3.50 deprecates `package:flutter/material.dart` and `package:flutter/cupertino.dart`, and `flutter create` now uses `material_ui`. Do not migrate an existing project unless the request asks for it; then run `dart fix --apply --code=migrate_design_widgets`. Design libraries stay out of `domain/`, `data/`, and `core/services/`.

## Dependency direction

The call chain is page → Cubit → use case → repository contract → repository implementation → datasource → core service. A call that can fail returns `Either<Failure, T>` or `TaskEither<Failure, T>`, and the Cubit folds that result into its state. A repository method that watches changes returns a `Stream` instead. `watchSession` emits entities that were already saved. A watch over a source that can fail, such as the database, emits `Either<Failure, T>`, so the datasource still maps that error to a `Failure`. Code examples for each step live in the skill `flutter-apply-architecture-best-practices`.

Domain imports neither `data/` nor `presentation/`, and it does not import Flutter or `lib/ui/`.

Data implements domain contracts and maps models to entities. It does not import presentation or `lib/ui/`.

Presentation calls a use case, with one exception: a Cubit may call a repository when the operation forwards a single repository call and adds no validation, branching, or mapping. Any business rule belongs in a use case. Presentation never constructs a service, a datasource, or a repository implementation, and it does not import `lib/ui/` or `lib/shared/`.

`lib/ui/` and `lib/shared/` may import any feature. A page provides Cubits and passes state and callbacks to its widgets.

## Cubit and UI

`Cubit<State>` is the only app state holder for features and for UI. Do not add `Bloc`, event classes, `Provider`, Riverpod, GetX, or `ChangeNotifier` for that state.

`BlocBuilder`, `BlocListener`, and `BlocSelector` are allowed on a Cubit. Using them does not allow a `Bloc` subclass.

Put Cubits in the right home:

- Feature Cubits under `features/<feature>/presentation/cubit/`: domain-facing state (session, load profile, one-shot actions without form fields).
- UI Cubits under `ui/<screen>/cubits/` or `shared/cubits/`: every widget-interaction concern — forms, switches, radio groups, checkboxes, dropdowns, password visibility, filters, steppers, and similar. Widgets do not own that logic.

- Expose methods for user actions (`load`, `signIn`, `submit`, `toggleObscure`, `selectOption`).
- Emit immutable states. Prefer a `sealed class` with `initial`, `loading`, `loaded`, and `failure` when those phases differ. A form is the exception: it uses one state class with its `FormzInput` fields, `FormzMixin`, a `FormzSubmissionStatus`, and any UI flags the form needs (password obscured, selected radio), so field values survive loading and failure. Write that class with Freezed when the project uses Freezed, and by hand otherwise. Never use a Freezed union for a form.
- States, entities, and `Failure` types have value equality so Cubit tests can compare them. Use Freezed only when the project already depends on it. Otherwise extend `Equatable`, adding `equatable` when the project has neither, and write `copyWith` by hand. Do not add Freezed to a project that does not use it.
- Handle loading, success, and failure. Ignore a repeated submit while a request is in flight when a double submit would matter.
- After an `await`, or inside a watch listener, return when `isClosed` is true before calling `emit`.
- A page provides its Cubits with `BlocProvider(create: (_) => getIt<XCubit>())` and renders a view widget that receives state and callbacks. Previews and widget tests target the view. In a form, the field widgets are the views, each rebuilt by its own `BlocSelector`.
- One widget class per file. A `StatelessWidget` or `StatefulWidget` (including the page) is the only widget in that file. Do not declare private sibling widgets (`_View`, `_Body`, `_Row`) in the same file. Put each child under `ui/<screen>/widgets/` (or `core/widgets/` when shared) and export it from the barrel. The page file contains only the page widget.
- Keep each widget file at or under 180 lines. When creating or editing a widget that would exceed 180 lines, extract coherent child widgets into their own files under `ui/<screen>/widgets/` and export them from that folder's `widgets.dart` barrel (or into `core/widgets/` when a second page or another widget needs them). Do not grow a single `build()` with private `_build*` helpers as a substitute for separate widgets. Do not place screen-only widgets as loose files next to the page.
- Trigger navigation, dialogs, and snackbars from a `BlocListener`, never from `build()`.
- `StatefulWidget` and `setState` are allowed only for ephemeral host state that is not user choice: focus nodes and `AnimationController`s. An `AnimationController` lives in that widget, never in a Cubit or its state. Do not use `setState` for forms, switches, radios, checkboxes, dropdowns, password visibility, or any other control value — that state lives in a UI Cubit under `ui/<screen>/cubits/` or `shared/cubits/`.
- Form field values and control values live in the Cubit. Use `initialValue` and `onChanged`, not a `TextEditingController`, unless the Cubit must write the text (prefill for editing, clearing, autocomplete).

## Errors

The datasource is the only place that maps an exception to a `Failure`. It calls the core service, decodes with `fromJson` (or `fromRow` for a database row), and maps any exception with the project's helper in `core/errors/` (shown as `mapToFailure` in the skills). If no helper exists, create one there once and reuse it. Do not write a mapping function per feature. The helper keeps the error and stack trace of an unexpected exception in `UnexpectedFailure` and reports it through the project's logger or crash reporter when one exists, so programming errors are not hidden. A use case may still return a domain `Failure` with `TaskEither.left` when a business rule fails. It does not catch exceptions.

The repository does not catch exceptions. It converts the model to an entity (`.map((model) => model.toEntity())`) and may combine datasources or cache.

An expired session is handled once, not per screen. When a request that carried a token gets a 401, the `NetworkService` impl reports it on `SessionEvents`, and the auth repository deletes the token and publishes a signed-out session. Pages and Cubits do not sign out on `UnauthorizedFailure`.

Token refresh is opt-in. Add it only when the request asks for it or the project already has it; otherwise a 401 on a request with a token ends the session. When it is requested, follow the token refresh section in `flutter-use-http-package`.

Presentation turns a `Failure` into text with the shared extension in `core/errors/`. A feature matches its own failures first and falls back to that extension. Do not show raw exceptions or `toString()` to the user.

Use the result type of the nearest feature (`Either` or `TaskEither`). Do not throw for an expected failure (network, validation, not found, unauthorized). Handle both sides of the result. Do not swallow a failure: each one ends in a state or a message, or in a decision the code makes on purpose, such as ending the session locally when deleting the token fails. Do not nest `Either` or `TaskEither`. Do not add a second functional error library.

## Dependency injection

Register dependencies with `injectable` and resolve them through the project's `getIt` from `core/di/`. Constructor injection only. Do not resolve `getIt` inside a service, datasource, repository, use case, or Cubit. Never call `GetIt.I.register*` by hand in app code; only an integration test may register a fake, in a scope pushed with `getIt.pushNewScope` after the DI setup runs.

Copy the annotation from the nearest registration. When no sample exists, use:

- `@LazySingleton(as: ServiceInterface)` for a core service impl.
- `@lazySingleton` for a core class that wraps no SDK and has one implementation, such as `SessionEvents`.
- `@lazySingleton` for a datasource, with no contract. Add a datasource contract only when there are two implementations (remote and local, or one per flavor with `@Environment`) or sibling datasources already have contracts.
- `@LazySingleton(as: RepositoryContract)` for a repository implementation.
- `@injectable` for use cases, feature Cubits, and UI Cubits under `ui/<screen>/cubits/` or `shared/cubits/`.
- `@lazySingleton` for an app-wide Cubit, such as the session, that the router or several pages read. Provide it once above `MaterialApp.router` with `BlocProvider.value`.
- A `@lazySingleton` getter in a `@module` under `core/di/` for an SDK instance.

Regenerate the injection config with the project's existing `build_runner` command when registrations change. Integration tests call the project's DI setup before `pumpWidget`: `configureDependencies()`, or `configureDependencies('<flavor>')` when the project has flavors. Do not add another DI library.

## Navigation, imports, and safety

Use the project's GoRouter setup. Add routes beside the existing route table in `core/router/`. Do not add another navigation package. A redirect reads app-wide Cubits, not services, and refreshes through a `Listenable` adapter over the Cubit stream; that adapter is the one allowed `ChangeNotifier` because it is not feature state.

Match the import style of the file you are editing. Do not mix a new `package:` import style into a feature that uses relative imports, or the reverse.

Use public-API barrels across `lib/`, not a barrel in every nested folder. Always create the barrels listed below when that folder exists (`widgets/widgets.dart`, `cubits/cubits.dart`, feature root, core areas). For any other folder, create a barrel when a second consumer needs it, or follow the project's existing barrel pattern.

- Feature: one barrel at the feature root (`features/authentication/authentication.dart`). Export `domain/` (entities, failures, and contracts when outsiders need them) and the feature Cubits and states under `presentation/`. Never export `data/` (models, datasources, repository implementations), a page, or a UI Cubit. Pages and UI Cubits live in `lib/ui/` or `lib/shared/`.
- Core: one barrel per stable area (`core/errors/errors.dart`, `core/forms/forms.dart`, `core/router/router.dart`, `core/theme/theme.dart`, `core/widgets/widgets.dart`, and the service interface folder under `core/services/<capability>/`). Never re-export an SDK or a `*_service_impl.dart`.
- Screen widgets: one barrel at `ui/<screen>/widgets/widgets.dart` that exports every widget in that folder. The page imports that barrel; do not import individual widget files from outside the folder unless a test or preview needs a single widget.
- Screen UI Cubits: one barrel at `ui/<screen>/cubits/cubits.dart` that exports every Cubit and state in that folder. Shared UI Cubits use `shared/cubits/cubits.dart`. The page imports the barrel; do not import individual Cubit files from outside the folder unless a test needs a single type.
- `lib/ui/` screen roots and `app/`: no page-level or app-level barrels unless the project already has them. Pages and the root `App` are leaves; they import feature barrels, core public barrels, and their own `widgets/widgets.dart` and `cubits/cubits.dart` whenever those folders exist.
- Prefer the public barrel when it exists. Otherwise import the concrete file. Do not add a barrel that only re-exports a single private implementation.

Do not hardcode secrets, tokens, or passwords. Do not log them. Store sensitive local values through the secure storage service in `core/services/secure_storage/`, never in preferences or the database. Environment config and flavors follow the Flutter Flavors rule. Do not add an environment system as part of an unrelated change.

## Tests

Use the project's mock library. When the project has none, add `mocktail` and `bloc_test` as dev dependencies, even when a `dart-*` skill suggests `mockito`. Mock the dependency one layer down: the core service for a datasource, the repository contract for a use case, and the use case for a Cubit. Test Cubits with `blocTest`. Register a fallback value in `setUpAll` for each custom argument type used with `any()`.

## Reuse and scope

Keep each business rule, validation, and transformation in one place. Reuse an existing use case, service, helper, widget, input, or `Failure` before writing a new one.

Field validation (required, format, length) lives in a `FormzInput`. Business validation (account state, server-side policy, rules across entities) lives in the use case. Do not repeat either one in a Cubit, a widget, or the other layer.

Do not add a base Cubit, generic repository, shared helper, or option that the current request does not need. When two pieces of code only look alike but change for different reasons, keep them separate rather than forcing a shared abstraction.

## Done

The change is done when the new feature code follows the nearest feature, state is a Cubit, business rules sit in a use case, UI control logic (forms, switches, radios, and similar) lives in a UI Cubit under `ui/<screen>/cubits/` or `shared/cubits/` rather than in widgets, the datasource maps exceptions to a `Failure`, infrastructure SDKs are imported only in a core service impl or a DI module (Drift also in `core/services/database/`), dependencies come from the constructor, every new or edited widget file contains exactly one widget class, and every new or edited widget file stays at or under 180 lines (split into child widgets when it would not). Tests cover the new behavior when it can fail or branch. Generated files were regenerated, not edited. The commands that ran, and any that could not run, are stated in the summary.
