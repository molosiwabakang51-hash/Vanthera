# Development Guide

## Environment
Use Android Studio with a compatible JDK and Android SDK. Exact versions must be selected and recorded when the first Gradle project is generated.

## Initial setup
1. Generate the Android project in this repository; do not import Astra source code.
2. Set namespace and application ID to `com.vanthera.agent`, subject to a package-name availability review.
3. Add and commit the Gradle wrapper.
4. Verify the Gradle version and debug compilation.
5. Add unit tests for core contracts before broad automation features.

## Suggested validation commands (after the wrapper exists)
```powershell
.\gradlew.bat --version
.\gradlew.bat testDebugUnitTest
.\gradlew.bat assembleDebug
```

Record physical-device tests separately from emulator tests. Never describe a build or test as successful unless it was actually run and its result inspected.
