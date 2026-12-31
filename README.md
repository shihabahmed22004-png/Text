# Offline Screen Text Extractor — Android starter

Native Android/Kotlin project for user-initiated, on-device OCR of the currently visible screen.

## Included
- Android MediaProjection screen capture after the system consent prompt.
- Bundled ML Kit Latin OCR model; recognition is performed locally.
- Extracted text opens in an editable/selectable screen with a Copy All button.
- OCR completion is delivered through a notification (tap it to open the result).
- Quick Settings tile opens the app's capture flow.
- Optional floating OCR launcher bubble.

## Build and install
1. Install Android Studio (a current stable release), Android SDK Platform 35, and a compatible JDK.
2. Open this project folder in Android Studio.
3. Allow Gradle sync and dependency downloads.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press Run. Grant notification permission if requested.
6. In the app, tap **Extract text from current screen** and approve Android's screen-sharing prompt.
7. Tap the resulting notification to view and copy the recognized text.
8. To use the floating bubble, grant **Display over other apps** permission, then enable it in the app.
9. Add **Extract screen text** to Quick Settings from the Android tile editor.

## Current limitations
- This is not yet a finished production app. It is a functional starter implementation, not device-tested in this environment.
- Android requires explicit user consent for screen capture. It cannot silently read every app.
- Secure/DRM windows may be blank or blocked.
- OCR currently uses the bundled Latin model. Other scripts require adding the appropriate bundled ML Kit model and language selection.
- Quick Settings launches the app because Android requires user-mediated capture consent.
- The floating bubble is a launcher; tapping it opens the app, where the capture permission flow starts.
- Lens-style tap-on-original-screen text selection and draggable OCR bounding-box overlays are not implemented yet.
- Android vendor background restrictions and screen-capture behavior vary; test on the target phone.

## Project configuration
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- compileSdk / targetSdk 35
- minSdk 26
