# Train Tracker Mobile App

Train Tracker is a Flutter-based mobile application project focused on making train journeys easier and more convenient. The project aims to provide users with access to train tracking and railway travel information through a mobile-friendly application.

Developed using Flutter and Dart, the application provides a foundation for building a cross-platform railway travel experience with an intuitive user interface.

## Key features

- Flutter-based mobile application development
- Train tracking and railway travel information as the core application focus
- Mobile-friendly user interface
- Cross-platform application structure
- Reusable Flutter components and widgets
- Asset management for application images and visual resources
- Android and iOS platform support
- Additional Flutter platform scaffolding for web and desktop environments

## Technology stack

- **Flutter** — Cross-platform application development framework
- **Dart** — Primary programming language
- **Material Design** — Flutter user interface components
- **Cupertino Icons** — iOS-style interface icons
- **Flutter Test** — Application testing framework
- **Flutter Lints** — Code analysis and development guidelines

## Repository layout (high level)

- `lib/` — Main Flutter application source code, screens, widgets, and application logic
- `assets/` — Application images and visual resources
- `assets/train.jpg` — Train image asset
- `assets/avatar.png` — Avatar image asset
- `assets/google.png` — Google image asset
- `assets/avatar.jpg` — Additional avatar image asset
- `android/` — Android application configuration and platform-specific files
- `ios/` — iOS application configuration and platform-specific files
- `web/` — Web application configuration
- `linux/` — Linux desktop application configuration
- `macos/` — macOS desktop application configuration
- `windows/` — Windows desktop application configuration
- `test/` — Application test files
- `pubspec.yaml` — Project metadata, dependencies, and asset configuration
- `pubspec.lock` — Dependency version lock file
- `analysis_options.yaml` — Dart and Flutter static analysis rules
- `.gitignore` — Git ignored files configuration

## Quick start (development)

### Prerequisites

Before running the project, make sure you have:

- Flutter SDK installed
- Dart SDK compatible with the project's Flutter version
- Android Studio or Visual Studio Code
- Android Emulator or a connected physical device
- Git installed

For Flutter installation instructions, visit the official documentation:

https://docs.flutter.dev/get-started/install

### 1. Clone the repository

```bash
git clone https://github.com/ChanukaWelagedara/Train-Tracker-Mobile-App.git

cd Train-Tracker-Mobile-App
```

### 2. Verify Flutter installation

Check whether Flutter is correctly installed and configured:

```bash
flutter doctor
```

### 3. Install dependencies

Download the project dependencies:

```bash
flutter pub get
```

### 4. Run the application

Start the application on an available emulator or connected device:

```bash
flutter run
```

To view the available devices:

```bash
flutter devices
```

You can also select a specific device from your development environment.

## Building the application

### Build for Android

Generate a release APK:

```bash
flutter build apk --release
```

The generated APK can be found under:

```text
build/app/outputs/flutter-apk/app-release.apk
```

### Build for Web

Build the web application:

```bash
flutter build web
```

### Build for Windows

Build the Windows application:

```bash
flutter build windows
```

### Build for Linux

Build the Linux application:

```bash
flutter build linux
```

### Build for macOS

Build the macOS application:

```bash
flutter build macos
```

Platform builds require the corresponding development tools and platform configuration.

## Testing

Run the available Flutter tests using:

```bash
flutter test
```

Analyze the project for potential issues:

```bash
flutter analyze
```

These commands help identify application issues and maintain code quality during development.

## Configuration & assets

- Application dependencies and project configuration are maintained in `pubspec.yaml`.
- Flutter and Dart SDK compatibility requirements are defined in `pubspec.yaml`.
- Application images and visual resources are maintained under `assets/`.
- Asset files must be registered in the Flutter assets section of `pubspec.yaml` before they can be loaded by the application.
- Platform-specific configurations are maintained in their respective directories.

To add a new asset, place the file in the appropriate assets directory and register it in `pubspec.yaml`.

Example:

```yaml
flutter:
  uses-material-design: true

  assets:
    - assets/train.jpg
    - assets/avatar.png
    - assets/google.png
    - assets/avatar.jpg
```

After modifying dependencies or asset configuration, run:

```bash
flutter pub get
```

## Development notes

- The application is developed using Flutter and Dart.
- Keep reusable interface components organized within the application source code.
- Follow Flutter development conventions when creating new screens and widgets.
- Maintain application assets under the `assets/` directory.
- Use meaningful names for classes, methods, variables, and files.
- Keep platform-specific configurations within their respective directories.
- Use `flutter analyze` to identify potential code quality issues.
- Use `flutter test` to validate application functionality.

## Troubleshooting

- **Flutter command not found:** Ensure the Flutter SDK is installed and added to your system PATH.
- **Dependency errors:** Run `flutter pub get` to download the required dependencies.
- **Device not detected:** Run `flutter devices` and verify that your emulator or physical device is connected.
- **Build failures:** Run `flutter doctor` to identify missing development tools or platform dependencies.
- **Asset loading errors:** Verify that the asset file exists and is correctly registered in `pubspec.yaml`.
- **Code analysis issues:** Run `flutter analyze` and review the reported warnings and errors.
- **Test failures:** Run `flutter test` and review the test output.

## Future improvements

Potential areas for extending the project include:

- Train schedule information and journey planning
- Train search and route information
- Real-time train status and tracking, subject to suitable railway data integration
- Railway station information
- Improved user interface and navigation
- Additional features to improve the railway travel experience

## Contributing

Contributions, suggestions, and feedback are welcome.

1. Fork the repository.
2. Create a separate branch for each feature or bug fix.
3. Implement your changes.
4. Test your changes using the available Flutter development tools.
5. Submit a pull request with a clear description of the changes.

For major changes, open an issue first to discuss the proposed implementation.

## License

No license has been specified for this repository yet.

If you intend to distribute this project as open-source software, consider adding an appropriate license, such as MIT or Apache-2.0, after reviewing the applicable license terms.

## Contact / Maintainer

**Chanuka Welagedara**

Computer Engineering Graduate | Software Engineer | AI/ML Engineer

- GitHub: https://github.com/ChanukaWelagedara
- Portfolio: https://chanuka-welagedara.netlify.app/

For questions, suggestions, or bug reports, please open an issue in this repository.

---

If you find this project interesting, consider giving the repository a ⭐ star!