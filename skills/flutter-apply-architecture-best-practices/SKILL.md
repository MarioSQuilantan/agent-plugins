---
name: flutter-apply-architecture-best-practices
description: Adds a Flutter feature using feature-first Clean Architecture with Cubit, use cases, FpDart, injectable, and core services. Use when structuring a project, adding a feature, or refactoring state management and layers.
metadata:
  model: manual
  last_modified: Wed, 04 Nov 2026 18:00:00 GMT
---
# Adding a Flutter Feature

Follow the Flutter Architecture rule. This skill is the workflow for that rule.

Do not introduce `ChangeNotifier`, `ViewModel`, `ListenableBuilder`, `Bloc` event classes, Provider, Riverpod, or GetX. Do not create a root layout of `lib/data` and `lib/domain`. Screens live in `lib/ui/`; business code stays in `features/`.

Read the nearest feature first and copy its folders, names, imports, annotations, and result type (`Either` or `TaskEither`). If that code contradicts the rule, new code follows the rule. Create a directory only when a file is about to live there.

## Workflow

Copy this checklist and complete it in order.

- [ ] **1. Entity.** Add an immutable domain entity under `features/<feature>/domain/entities/` with value equality (`Equatable`, or Freezed when the project uses it). No Flutter, JSON, or HTTP types.
- [ ] **2. Contract.** Add an abstract repository under `domain/repositories/`. Every method returns `Either<Failure, T>` or `TaskEither<Failure, T>`, except a `watch` method, which returns a `Stream`: of entities for a value that is already saved (`watchSession`), or of `Either<Failure, T>` when the source can fail, such as the database (`flutter-add-local-storage`).
- [ ] **3. Use case.** Add one class per business operation under `domain/use_cases/`, named `<Operation>UseCase` in `<operation>_use_case.dart`. Put business rules and branching here; field validation belongs in form inputs (`flutter-build-form`). A failure that only this feature produces extends `Failure` in `domain/failures/`. Skip the use case only when the operation forwards a single repository call and adds no rule.
- [ ] **4. Model.** Add a response model under `data/models/` with `fromJson`, `toJson`, and `toEntity()`, plus `fromRow` and `toRow` when the feature stores it in the database. Add a request type under `data/requests/` only when the call sends its own body or query object.
- [ ] **5. Core service.** Use the existing core service in `core/services/<capability>/` (`NetworkService`, `SecureStorageService`, `PreferencesService`, `DatabaseService`, and so on). If the package has no service yet, follow `flutter-wrap-package-service`, `flutter-use-http-package` for HTTP, or `flutter-add-local-storage` for preferences and the database.
- [ ] **6. Datasource.** Add the call under `data/datasources/`. Inject the core service, decode with `fromJson` or `fromRow`, and map exceptions to `Failure` with the helper in `core/errors/`. No SDK imports.
- [ ] **7. Repository.** Implement the contract under `data/repositories/`. Map the model with `toEntity()`. Do not catch exceptions here.
- [ ] **8. Feature Cubit.** When the screen has domain-facing state (load, watch, one-shot action without form fields), add one folder per Cubit under `presentation/cubit/<name>/` with `<name>_state.dart` and `<name>_cubit.dart`. Put a `sealed` state with value equality in the state file and a `Cubit<State>` in the Cubit file. The Cubit calls the use case and emits `initial`, `loading`, success, and `failure`. Ignore a repeated submit while a request is in flight. After an `await`, and inside a watch listener, return without emitting when the Cubit is closed. Do not leave several Cubits as loose files under `presentation/cubit/`. Do not put forms, switches, radios, or other widget-interaction Cubits here.
- [ ] **9. UI.** Add the page under `lib/ui/<screen>/<screen>_page.dart`. It may use feature Cubits and UI Cubits. Provide Cubits with `BlocProvider(create: (_) => getIt<XCubit>())` and render a view that receives state and callbacks. Widgets only this screen uses go under `lib/ui/<screen>/widgets/`, exported by `widgets/widgets.dart`. UI Cubits only this screen uses (forms, switches, radios, toggles, password visibility, filters) go under `lib/ui/<screen>/cubits/`, exported by `cubits/cubits.dart`; move a UI Cubit to `lib/shared/cubits/` when a second page needs it. The page imports those barrels. Move a widget to `core/widgets/` when a second page or another widget needs it. One widget class per file (no private `_View` / `_Body` / `_Row` siblings in the same file). Keep each widget file at or under 180 lines; if it would exceed that, extract child widgets into separate files in that `widgets/` folder and update the barrel, instead of private `_build*` helpers. Do not keep control values in `setState`. Render with `BlocBuilder` and trigger navigation, dialogs, and snackbars from a `BlocListener`. Forms follow `flutter-build-form`.
- [ ] **10. Register.** Use `@LazySingleton(as: Contract)` for the repository implementation, `@lazySingleton` for the datasource, `@injectable` for use cases, feature Cubits, and UI Cubits, and `@lazySingleton` for an app-wide Cubit such as the session. Regenerate the injection config with the project's `build_runner` command. Do not edit `*.config.dart` by hand.
- [ ] **11. Route.** Add the page to the existing GoRouter table.
- [ ] **12. Tests.** Test the datasource with a mocked core service, and test the use case and the Cubit transitions when the behavior can fail or branch. Use the mock library already in the project; when there is none, add `mocktail` and `bloc_test` as dev dependencies. Test Cubits with `blocTest`.
- [ ] **13. Checks.** Run the formatter, `dart analyze`, and the relevant tests. Report which commands ran.

## Where code goes

```text
lib/features/<feature>/
├── data/
│   ├── datasources/
│   ├── models/
│   ├── repositories/
│   └── requests/
├── domain/
│   ├── entities/
│   ├── failures/
│   ├── repositories/
│   └── use_cases/
└── presentation/
    └── cubit/
        └── <name>/
            ├── <name>_cubit.dart
            └── <name>_state.dart
lib/ui/<screen>/
├── <screen>_page.dart
├── cubits/
│   ├── cubits.dart
│   └── <name>/
│       ├── <name>_cubit.dart
│       └── <name>_state.dart
└── widgets/
    ├── widgets.dart
    └── <screen>_view.dart
lib/shared/cubits/
├── cubits.dart
└── <name>/
lib/core/forms/inputs/
lib/core/services/<capability>/
lib/core/widgets/
├── widgets.dart
└── <shared_widget>.dart
```

The root widget and bootstrap go in `app/`. The GoRouter table goes in `core/router/` and imports pages from `lib/ui/`. Environment config goes in `core/config/`. Injection setup and SDK modules go in `core/di/`. Exceptions, the shared failures, the exception-to-`Failure` helper, and the `Failure`-to-message extension go in `core/errors/`. Every `FormzInput` goes in `core/forms/inputs/`. Every core service goes in its own folder under `core/services/`, with the types only it uses: `NetworkService` and `SessionEvents` in `network/`, `SecureStorageService` and `StorageKeys` in `secure_storage/`, `PreferencesService` in `preferences/`, `DatabaseService` and the Drift schema in `database/`. Theme, typography, and text helpers go in `core/theme/` (`flutter-apply-responsive-text`). A widget used by a second page or by another widget goes in `core/widgets/`.

Move other feature code into `core/` only when two features already use it. A feature never imports `lib/ui/`, `lib/shared/`, or `core/widgets/`. Other `core/` code never imports a feature, `lib/ui/`, or `lib/shared/`, except `core/router/`, which may import pages and app-wide Cubits for redirects.

Public-API barrels follow the Flutter Architecture rule: one feature-root barrel that exports `domain/` plus feature Cubits and states, core barrels per stable area (including `core/router/` and `core/widgets/widgets.dart`), a `widgets/widgets.dart` barrel and a `cubits/cubits.dart` barrel under each screen that has screen-only widgets or UI Cubits, `shared/cubits/cubits.dart` for shared UI Cubits, and no page-level or app-level barrels under `lib/ui/` or `app/` unless the project already has them. Whenever `widgets/` or `cubits/` exists, its barrel must exist and the page must import it. Never export `data/`, a page, or a UI Cubit from a feature barrel. Prefer the public barrel when it exists; otherwise import the concrete file.

## Call chain

The example is sign-in end to end: authenticate remotely, apply a business rule, persist the token, and publish the session that the router reads.

Domain entity and contract. The token is an opaque string; the domain does not know how it is stored or sent:

```dart
class AuthSession extends Equatable {
  const AuthSession({required this.user, required this.accessToken});

  final User user;
  final String accessToken;

  @override
  List<Object?> get props => [user, accessToken];
}

abstract class AuthRepository {
  TaskEither<Failure, AuthSession> signIn({
    required String email,
    required String password,
  });
  TaskEither<Failure, Unit> saveSession(AuthSession session);
  TaskEither<Failure, Unit> signOut();
  TaskEither<Failure, User?> restoreSession();
  User? get currentUser;
  Stream<User?> watchSession();
}
```

```dart
// features/authentication/domain/failures/email_not_verified_failure.dart
class EmailNotVerifiedFailure extends Failure {
  const EmailNotVerifiedFailure();
}
```

Datasources map exceptions to a `Failure`. A use case may still return a domain `Failure` with `TaskEither.left`, as `SignInUseCase` does below. The remote datasource calls the API; the local one stores the token through `SecureStorageService` with the shared key from `core/services/secure_storage/storage_keys.dart`:

```dart
@lazySingleton
class AuthRemoteDataSource {
  AuthRemoteDataSource(this._network);

  final NetworkService _network;

  TaskEither<Failure, AuthSessionModel> signIn(SignInRequest request) =>
      TaskEither.tryCatch(
        () async {
          final json = await _network.post(
            '/auth/login',
            body: request.toJson(),
            authenticated: false,
          );
          return AuthSessionModel.fromJson(json as Map<String, dynamic>);
        },
        mapToFailure,
      );

  TaskEither<Failure, UserModel> fetchCurrentUser() => TaskEither.tryCatch(
        () async {
          final json = await _network.get('/auth/me');
          return UserModel.fromJson(json as Map<String, dynamic>);
        },
        mapToFailure,
      );
}

@lazySingleton
class AuthLocalDataSource {
  AuthLocalDataSource(this._storage);

  final SecureStorageService _storage;

  TaskEither<Failure, String?> readToken() => TaskEither.tryCatch(
        () => _storage.read(StorageKeys.accessToken),
        mapToFailure,
      );

  TaskEither<Failure, Unit> saveToken(String token) => TaskEither.tryCatch(
        () async {
          await _storage.write(StorageKeys.accessToken, token);
          return unit;
        },
        mapToFailure,
      );

  TaskEither<Failure, Unit> deleteToken() => TaskEither.tryCatch(
        () async {
          await _storage.delete(StorageKeys.accessToken);
          return unit;
        },
        mapToFailure,
      );
}
```

```dart
// core/services/secure_storage/storage_keys.dart
abstract final class StorageKeys {
  static const accessToken = 'access_token';
}
```

Repository, which combines both datasources, maps without catching, and publishes the session only after it is saved. It exposes the current user synchronously, so the session Cubit starts from the saved session whenever it is created. It also ends the session when `SessionEvents` reports an expired token:

```dart
@LazySingleton(as: AuthRepository)
class AuthRepositoryImpl implements AuthRepository {
  AuthRepositoryImpl(this._remote, this._local, SessionEvents sessionEvents) {
    sessionEvents.expired.listen((_) => _expireSession());
  }

  final AuthRemoteDataSource _remote;
  final AuthLocalDataSource _local;
  final _session = StreamController<User?>.broadcast();
  User? _currentUser;

  @override
  User? get currentUser => _currentUser;

  void _publish(User? user) {
    _currentUser = user;
    _session.add(user);
  }

  @override
  TaskEither<Failure, AuthSession> signIn({
    required String email,
    required String password,
  }) =>
      _remote
          .signIn(SignInRequest(email: email, password: password))
          .map((model) => model.toEntity());

  @override
  TaskEither<Failure, Unit> saveSession(AuthSession session) =>
      _local.saveToken(session.accessToken).map((_) {
        _publish(session.user);
        return unit;
      });

  @override
  TaskEither<Failure, Unit> signOut() => TaskEither(() async {
        final result = await _local.deleteToken().run();
        _publish(null);
        return result;
      });

  @override
  TaskEither<Failure, User?> restoreSession() =>
      _local.readToken().flatMap<User?>(
            (token) => token == null
                ? TaskEither.right(null)
                : _remote.fetchCurrentUser().map((model) {
                    final user = model.toEntity();
                    _publish(user);
                    return user;
                  }),
          );

  @override
  Stream<User?> watchSession() => _session.stream;

  Future<void> _expireSession() async {
    await _local.deleteToken().run();
    _publish(null);
  }
}
```

`signOut` and `_expireSession` end the session in memory even when deleting the token fails, so `currentUser` and the session Cubit always agree. `signOut` still returns the failure to its caller.

Use case with a business rule. In this example `User` also has an `isEmailVerified` field. Field checks such as "required" already ran in the form inputs. The session is saved only when the rule passes, so the router never sees a session that is about to be rejected:

```dart
class SignInParams extends Equatable {
  const SignInParams({required this.email, required this.password});

  final String email;
  final String password;

  @override
  List<Object?> get props => [email, password];
}

@injectable
class SignInUseCase {
  SignInUseCase(this._repository);

  final AuthRepository _repository;

  TaskEither<Failure, User> call(SignInParams params) => _repository
      .signIn(email: params.email, password: params.password)
      .flatMap(
        (session) => session.user.isEmailVerified
            ? _repository.saveSession(session).map((_) => session.user)
            : TaskEither.left(const EmailNotVerifiedFailure()),
      );
}
```

The sign-in screen has input fields, so its Cubit is the form Cubit in `flutter-build-form`, which calls `SignInUseCase`. It does not navigate on success: the session Cubit changes, and the router redirect in `flutter-setup-declarative-routing` moves the user.

App-wide session Cubit. Watching, restoring, and signing out each forward a single repository call, so it calls the repository directly. Put the state and Cubit in `presentation/cubit/session/session_state.dart` and `presentation/cubit/session/session_cubit.dart`:

```dart
// features/authentication/presentation/cubit/session/session_state.dart
sealed class SessionState extends Equatable {
  const SessionState();

  @override
  List<Object?> get props => [];
}

class SessionUnauthenticated extends SessionState {
  const SessionUnauthenticated();
}

class SessionAuthenticated extends SessionState {
  const SessionAuthenticated(this.user);
  final User user;

  @override
  List<Object?> get props => [user];
}

// features/authentication/presentation/cubit/session/session_cubit.dart
@lazySingleton
class SessionCubit extends Cubit<SessionState> {
  SessionCubit(this._repository)
      : super(_stateFor(_repository.currentUser)) {
    _subscription = _repository.watchSession().listen((user) {
      if (isClosed) return;
      emit(_stateFor(user));
    });
  }

  final AuthRepository _repository;
  late final StreamSubscription<User?> _subscription;

  static SessionState _stateFor(User? user) => user == null
      ? const SessionUnauthenticated()
      : SessionAuthenticated(user);

  Future<void> restore() async {
    final result = await _repository.restoreSession().run();
    if (isClosed) return;
    emit(_stateFor(result.getOrElse((_) => null)));
  }

  Future<void> signOut() async {
    await _repository.signOut().run();
  }

  @override
  Future<void> close() {
    _subscription.cancel();
    return super.close();
  }
}
```

`signOut` needs no branch: the repository publishes `null` in both cases, and the subscription emits `SessionUnauthenticated`. Ending the session locally when deleting the token fails is a deliberate decision, not a swallowed failure; the server rejects the leftover token on the next launch.

`restoreSession` keeps the user signed in across launches. It returns `null` when no token is stored; otherwise it loads the user with `fetchCurrentUser` and publishes it. `bootstrap` is async and awaits `getIt<SessionCubit>().restore()` before `runApp`, so the first redirect already sees the restored session. A failed restore leaves the user signed out but keeps the token, so an offline launch does not sign the user out; a rejected token is removed through `SessionEvents`. An expired token needs no code in pages or Cubits: `SessionEvents` reaches the repository, the session stream emits `null`, and the router redirect sends the user to `/login`.

A screen that loads data or performs one action uses a sealed state. For a profile screen backed by a `GetProfileUseCase` that returns `TaskEither<Failure, User>`, put the files in `presentation/cubit/profile/`:

```dart
// features/<feature>/presentation/cubit/profile/profile_state.dart
sealed class ProfileState extends Equatable {
  const ProfileState();

  @override
  List<Object?> get props => [];
}

class ProfileInitial extends ProfileState {
  const ProfileInitial();
}

class ProfileLoading extends ProfileState {
  const ProfileLoading();
}

class ProfileLoaded extends ProfileState {
  const ProfileLoaded(this.user);
  final User user;

  @override
  List<Object?> get props => [user];
}

class ProfileFailure extends ProfileState {
  const ProfileFailure(this.failure);
  final Failure failure;

  @override
  List<Object?> get props => [failure];
}

// features/<feature>/presentation/cubit/profile/profile_cubit.dart
@injectable
class ProfileCubit extends Cubit<ProfileState> {
  ProfileCubit(this._getProfileUseCase) : super(const ProfileInitial());

  final GetProfileUseCase _getProfileUseCase;

  Future<void> load() async {
    if (state is ProfileLoading) return;
    emit(const ProfileLoading());
    final result = await _getProfileUseCase().run();
    if (isClosed) return;
    result.fold(
      (failure) => emit(ProfileFailure(failure)),
      (user) => emit(ProfileLoaded(user)),
    );
  }
}
```

```dart
// lib/ui/profile/profile_page.dart — only the page widget in this file
import 'widgets/widgets.dart';

class ProfilePage extends StatelessWidget {
  const ProfilePage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => getIt<ProfileCubit>()..load(),
      child: BlocBuilder<ProfileCubit, ProfileState>(
        builder: (context, state) => ProfileView(
          state: state,
          onRetry: context.read<ProfileCubit>().load,
        ),
      ),
    );
  }
}
```

`ProfileView` lives alone in `lib/ui/profile/widgets/profile_view.dart` and is exported from `lib/ui/profile/widgets/widgets.dart`. It is a `StatelessWidget` that takes `state` and `onRetry` and renders one branch per sealed state with a `switch`. It never reads the Cubit, so previews and widget tests pump it with plain values. Any navigation, dialog, or snackbar runs from a `BlocListener` in the page, not from the view. Neither widget calls the repository, the datasource, or a service.
