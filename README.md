# AIU E-Learning

A cross-platform Flutter client for the Albukhary International University (AIU) e-learning portal, with connectivity handling, in-app navigation control and external document hand-off.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.0.1-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/AIU_elearning)](https://github.com/Syf-Almjd/AIU_elearning/commits)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/AIU_elearning?style=flat)](https://github.com/Syf-Almjd/AIU_elearning/stargazers)

## What it does

The app wraps the university's Moodle-based e-learning site (`elearning.aiu.edu.my`) in a native Flutter shell so students get a mobile-friendly entry point with proper back navigation, a loading indicator and a clear offline state. The course content itself is served by the AIU portal; this project is the client around it.

## Features

- **Embedded portal** - loads `https://elearning.aiu.edu.my/` in a `webview_flutter` view with JavaScript enabled and pinch-to-zoom.
- **Domain restriction** - in-app navigation is allowed only for URLs containing `aiu.edu.my`; other links are blocked.
- **Document hand-off** - links to `.pdf` and `.pptx` files are opened in the external application instead of the WebView.
- **Back-button handling** - Android back navigates the WebView history first and only then leaves the screen.
- **Offline detection** - listens to `connectivity_plus` changes and resolves the portal hostname before showing the app, otherwise shows a "no connection" screen with a retry animation.
- **Loading feedback** - page-load progress percentage and animated loader while pages load.
- **Multi-platform scaffold** - Android, iOS, web, macOS, Windows and Linux runners are present (the app is primarily developed and screenshotted on Android).
- **Over-the-air patching setup** - `shorebird.yaml` is configured for [Shorebird](https://shorebird.dev) code push.

## Screenshots

Captured on Android against the live portal (account content visible in the screenshots is from the author's own student account).

| | | |
|---|---|---|
| <img src="assets/screenshots/7.png" width="200" alt="Screenshot 1"> | <img src="assets/screenshots/2.png" width="200" alt="Screenshot 2"> | <img src="assets/screenshots/3.png" width="200" alt="Screenshot 3"> |
| <img src="assets/screenshots/4.png" width="200" alt="Screenshot 4"> | <img src="assets/screenshots/5.png" width="200" alt="Screenshot 5"> | <img src="assets/screenshots/6.png" width="200" alt="Screenshot 6"> |

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (Material 3), Dart SDK `>=3.0.1 <4.0.0` |
| Web content | [`webview_flutter`](https://pub.dev/packages/webview_flutter) |
| Connectivity | [`connectivity_plus`](https://pub.dev/packages/connectivity_plus) + DNS lookup |
| External links | [`url_launcher`](https://pub.dev/packages/url_launcher) |
| UI | [`loading_animation_widget`](https://pub.dev/packages/loading_animation_widget) |
| Delivery | Shorebird code push (config only), `flutter_launcher_icons` |

## Architecture

```mermaid
flowchart TD
    A["main.dart<br/>MyApp"] --> B["MyConnectivity<br/>connectivity_plus + DNS lookup"]
    B -->|"portal reachable"| C["MyHomePage<br/>WebViewWidget"]
    B -->|"offline"| D["Offline screen<br/>retry state"]
    C --> E{"NavigationDelegate"}
    E -->|".pdf / .pptx"| F["url_launcher<br/>external app"]
    E -->|"URL contains aiu.edu.my"| G["Load in WebView"]
    E -->|"any other URL"| H["Blocked"]
```

## Project structure

```
AIU_elearning/
├── lib/
│   ├── main.dart          # App root, connectivity stream, offline screen
│   └── MyHomePage.dart    # WebView, navigation rules, back handling, loader
├── assets/                # Logo, offline image, screenshots
├── android/ ios/ web/     # Platform runners
├── macos/ linux/ windows/
├── test/
├── pubspec.yaml
└── shorebird.yaml
```

## Getting started

**Prerequisites:** [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart `>=3.0.1`, and an Android/iOS device or emulator.

```bash
git clone https://github.com/Syf-Almjd/AIU_elearning.git
cd AIU_elearning
flutter pub get
flutter run
```

An internet connection is required; a valid AIU student account is needed to see course content after the portal's own login page loads.

## Status

Small personal project built as a student at AIU. The app is a thin client around the university portal and does not implement courses, grading or messaging itself; those features belong to the AIU e-learning platform. The widget test file is currently commented out, so there is no automated test coverage.

## License

Released under the [MIT License](LICENSE).

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
