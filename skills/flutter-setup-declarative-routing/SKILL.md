---
name: flutter-setup-declarative-routing
description: Configure `MaterialApp.router` using a package like `go_router` for advanced URL-based navigation. Use when developing web applications or mobile apps that require specific deep linking and browser history support.
metadata:
  model: models/gemini-3.1-pro-preview
  last_modified: Fri, 30 Oct 2026 21:00:00 GMT
---
# Implementing Routing and Deep Linking

Follow the Flutter Architecture rule. The route table lives in `lib/core/router/`, pages live in `lib/ui/`, and `bootstrap` in `app/` is the only startup code. The section "Router in a Clean Architecture Project" is the one to follow. The `main.dart` sample below is only for a project that does not follow that rule.

## Contents
- [Core Concepts](#core-concepts)
- [Workflow: Initializing the Application and Router](#workflow-initializing-the-application-and-router)
- [Workflow: Router in a Clean Architecture Project](#workflow-router-in-a-clean-architecture-project)
- [Workflow: Configuring Platform Deep Linking](#workflow-configuring-platform-deep-linking)
- [Workflow: Implementing Nested Navigation](#workflow-implementing-nested-navigation)
- [Examples](#examples)

## Core Concepts

Use the `go_router` package for declarative routing in Flutter. It provides a robust API for complex routing scenarios, deep linking, and nested navigation. 

- **GoRouter**: The central configuration object defining the application's route tree.
- **GoRoute**: A standard route mapping a URL path to a Flutter screen.
- **ShellRoute / StatefulShellRoute**: Wraps child routes in a persistent UI shell (e.g., a `BottomNavigationBar`). `StatefulShellRoute` maintains the state of parallel navigation branches.
- **Path URL Strategy**: Removes the default `#` fragment from web URLs, essential for clean deep linking across platforms.

## Workflow: Initializing the Application and Router

Follow this workflow to bootstrap a new Flutter application with `go_router` and configure the root routing mechanism.

### Task Progress
- [ ] Create the Flutter application.
- [ ] Add the `go_router` dependency.
- [ ] Configure the URL strategy for web/deep linking.
- [ ] Implement the `GoRouter` configuration.
- [ ] Bind the router to `MaterialApp.router`.

### 1. Scaffold the Application
Run the following commands to create the app and add the required routing package:
```bash
flutter create <app-name>
cd <app-name>
flutter pub add go_router
```

### 2. Configure the Router
Skip this sample when the project follows the Flutter Architecture rule. It is a standalone app with the router in `main.dart`. Add `flutter_web_plugins` from the Flutter SDK (`flutter pub add flutter_web_plugins --sdk=flutter`) before importing it, or the analyzer reports `depend_on_referenced_packages`.

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import 'package:flutter_web_plugins/url_strategy.dart';

void main() {
  // Use path URL strategy to remove the '#' from web URLs
  usePathUrlStrategy();
  runApp(const MyApp());
}

final GoRouter _router = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
      routes: [
        GoRoute(
          path: 'details/:id',
          builder: (context, state) => DetailsScreen(id: state.pathParameters['id']!),
        ),
      ],
    ),
  ],
  errorBuilder: (context, state) => ErrorScreen(error: state.error),
);

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: _router,
      title: 'Routing App',
    );
  }
}
```

## Workflow: Router in a Clean Architecture Project

In a project that follows the Flutter Architecture rule, the router is not a global in `main.dart`:

- Put the route table in `lib/core/router/app_router.dart`. It imports pages from `lib/ui/`, not from a feature folder's `data/` or `ui` widgets. It may import app-wide Cubits needed for redirects.
- Read auth state from an app-wide session Cubit registered as `@lazySingleton`, never from a service or repository.
- Refresh redirects with a `Listenable` adapter over the Cubit stream. It is the one allowed `ChangeNotifier`, because it holds no feature state.
- Provide the session Cubit once above `MaterialApp.router` with `BlocProvider.value`.

```dart
// lib/core/router/stream_listenable.dart
class StreamListenable extends ChangeNotifier {
  StreamListenable(Stream<Object?> stream) {
    _subscription = stream.listen((_) => notifyListeners());
  }

  late final StreamSubscription<Object?> _subscription;

  @override
  void dispose() {
    _subscription.cancel();
    super.dispose();
  }
}
```

```dart
// lib/core/router/app_router.dart
@lazySingleton
class AppRouter {
  AppRouter(this._session);

  final SessionCubit _session;

  late final GoRouter config = GoRouter(
    initialLocation: '/',
    refreshListenable: StreamListenable(_session.stream),
    redirect: (context, state) {
      final signedIn = _session.state is SessionAuthenticated;
      final atLogin = state.matchedLocation == '/login';
      if (!signedIn) {
        if (atLogin) return null;
        final from = state.uri.toString();
        return from == '/'
            ? '/login'
            : Uri(path: '/login', queryParameters: {'from': from}).toString();
      }
      if (atLogin) return _safeReturn(state.uri.queryParameters['from']);
      return null;
    },
    routes: [
      GoRoute(path: '/login', builder: (context, state) => const LoginPage()),
      GoRoute(path: '/', builder: (context, state) => const HomePage()),
    ],
  );

  static String _safeReturn(String? from) =>
      from != null && from.startsWith('/') && !from.startsWith('//') ? from : '/';
}
```

The redirect keeps a deep link: a signed-out user who opens `/orders/42` signs in and returns there. `_safeReturn` accepts only an in-app path, so a crafted `from` cannot send the user to another site. The redirect reads query parameters from `state.uri`, which requires go_router 13.2.0 or later; on an older version, upgrade go_router or redirect to `/login` without `from`. `bootstrap` restores the session before `runApp`, so a signed-in user never sees `/login` at startup.

When the app targets web, add `flutter_web_plugins` from the Flutter SDK and call `usePathUrlStrategy()` at the start of `bootstrap`, before `runApp`. A flavor entry point stays a one-line call to `bootstrap`.

Name a route when something navigates to it with `goNamed`:

```dart
GoRoute(
  path: '/details/:id',
  name: 'details',
  builder: (context, state) => DetailsPage(id: state.pathParameters['id']!),
),
```

```dart
// lib/app/app.dart
class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider.value(
      value: getIt<SessionCubit>(),
      child: MaterialApp.router(
        theme: appTheme,
        localizationsDelegates: AppLocalizations.localizationsDelegates,
        supportedLocales: AppLocalizations.supportedLocales,
        routerConfig: getIt<AppRouter>().config,
      ),
    );
  }
}
```

`App` is the one place that registers the theme from `core/theme/` (`flutter-apply-responsive-text`), the localizations (`flutter-setup-localization`), and the router. Omit the localization lines when the project has none.

## Workflow: Configuring Platform Deep Linking

Configure the native platforms to intercept specific URLs and route them into the Flutter application.

### Task Progress
- [ ] Determine target platforms (iOS, Android, or both).
- [ ] Apply conditional configuration for Android (Manifest + Asset Links).
- [ ] Apply conditional configuration for iOS (Plist + Entitlements + AASA).
- [ ] Run `dart analyze` and fix what it reports.

### If configuring for Android:
1. **Modify `AndroidManifest.xml`**: Add the intent filter inside the `<activity>` tag for `.MainActivity`.
```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="http" android:host="yourdomain.com" />
    <data android:scheme="https" />
</intent-filter>
```
2. **Host `assetlinks.json`**: Serve the following JSON at `https://yourdomain.com/.well-known/assetlinks.json`.
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.yourcompany.yourapp",
    "sha256_cert_fingerprints": ["YOUR_SHA256_FINGERPRINT"]
  }
}]
```

### If configuring for iOS:
1. **Modify `Info.plist`**: Opt-in to Flutter's default deep link handler. 
*Note: If using a third-party deep linking plugin (e.g., `app_links`), set this to `NO` to prevent conflicts.*
```xml
<key>FlutterDeepLinkingEnabled</key>
<true/>
```
2. **Modify `Runner.entitlements`**: Add the associated domain.
```xml
<key>com.apple.developer.associated-domains</key>
<array>
  <string>applinks:yourdomain.com</string>
</array>
```
3. **Host `apple-app-site-association`**: Serve the following JSON (without a `.json` extension) at `https://yourdomain.com/.well-known/apple-app-site-association`.
```json
{
  "applinks": {
    "apps": [],
    "details": [{
      "appIDs": ["TEAM_ID.com.yourcompany.yourapp"],
      "paths": ["*"],
      "components": [{"/": "/*"}]
    }]
  }
}
```

### Validation Loop
Run `dart analyze`, then open a link and confirm the route.
- **Android**: Test using ADB.
  ```bash
  adb shell 'am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "https://yourdomain.com/details/123"' com.yourcompany.yourapp
  ```
- **iOS**: Test using `xcrun` on a booted simulator.
  ```bash
  xcrun simctl openurl booted https://yourdomain.com/details/123
  ```

## Workflow: Implementing Nested Navigation

Use `StatefulShellRoute` to implement persistent UI shells (like a bottom navigation bar) that maintain the state of their child routes.

### Task Progress
- [ ] Define `StatefulShellRoute.indexedStack` in the `GoRouter` configuration.
- [ ] Create `StatefulShellBranch` instances for each navigation tab.
- [ ] Implement the shell widget using `StatefulNavigationShell`.

```dart
// These routes go in AppRouter.config, next to the existing routes.
// The shell page lives in lib/ui/shell/ (one widget per file; children under widgets/).
StatefulShellRoute.indexedStack(
      builder: (context, state, navigationShell) {
        return ScaffoldWithNavBar(navigationShell: navigationShell);
      },
      branches: [
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/home',
              builder: (context, state) => const HomePage(),
            ),
          ],
        ),
        StatefulShellBranch(
          routes: [
            GoRoute(
              path: '/settings',
              builder: (context, state) => const SettingsPage(),
            ),
          ],
        ),
      ],
    );
```

## Examples

### High-Fidelity Shell Widget Implementation
Implement the UI shell that consumes the `StatefulNavigationShell` to handle branch switching. Put it in `lib/ui/shell/shell_page.dart` (or the project's shell folder name). One widget class per file; extract further UI into `lib/ui/shell/widgets/` with a `widgets.dart` barrel when the shell grows.

```dart
// lib/ui/shell/shell_page.dart
class ScaffoldWithNavBar extends StatelessWidget {
  const ScaffoldWithNavBar({
    required this.navigationShell,
    super.key,
  });

  final StatefulNavigationShell navigationShell;

  void _goBranch(int index) {
    navigationShell.goBranch(
      index,
      // Support navigating to the initial location when tapping the active tab.
      initialLocation: index == navigationShell.currentIndex,
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: navigationShell,
      bottomNavigationBar: NavigationBar(
        selectedIndex: navigationShell.currentIndex,
        onDestinationSelected: _goBranch,
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: 'Home'),
          NavigationDestination(icon: Icon(Icons.settings), label: 'Settings'),
        ],
      ),
    );
  }
}
```

### Programmatic Navigation
Use the `context.go()` and `context.push()` extension methods provided by `go_router`.

```dart
// Replaces the current route stack with the target route (Declarative)
context.go('/details/123');

// Pushes the target route onto the existing stack (Imperative)
context.push('/details/123');

// Navigates using a named route and path parameters
context.goNamed('details', pathParameters: {'id': '123'});

// Pops the current route
context.pop();
```
