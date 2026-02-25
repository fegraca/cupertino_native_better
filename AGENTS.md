# Overview
- This project is a Flutter plugin which displays native iOS and MacOS widgets in Flutter using platform channels.
- The Flutter widgets are in the lib/components directory.
- Look at previous widgets when creating a new one to match the style.
- Each widget should have:
  - A separate file and class.
  - An example page in the example/demos directory
  - Corresponding Swift code for iOS and MacOS.
- Follow Flutter conventions for the Flutter widgets.
- After writing code, always check the Dart code with `flutter analyze`

## Cursor Cloud specific instructions

- **Flutter SDK** is installed at `/opt/flutter`. It is already on `PATH` via `~/.bashrc`.
- **Dart-only workflows** work on this Linux VM: `flutter pub get`, `flutter analyze`, `flutter test` (unit tests in `test/`).
- **Native iOS/macOS builds** require Xcode on macOS and cannot run in this environment. The plugin provides Flutter fallback widgets on non-Apple platforms.
- **Running the example app on Linux**: add Linux platform with `cd example && flutter create --platforms=linux .`, then `flutter build linux` or `flutter run -d linux`. You may need `libgtk-3-dev`, `ninja-build`, `cmake`, `clang`, and `libstdc++-14-dev` (already installed). Remove the generated `example/linux/` directory before committing.
- **Linting**: `flutter analyze` from the repo root covers both the plugin and the example app.
- **Unit tests**: `flutter test` from the repo root runs all tests in `test/`.
- The example app lives in `example/` with its own `pubspec.yaml` referencing the plugin via `path: ../`.