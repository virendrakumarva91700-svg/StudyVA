# Study VA — Android Studio starter project

**Project status:** runnable Android UI starter / prototype source. It is not a production app and no APK is included.

## Open in Android Studio
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Extract this ZIP.
3. Android Studio → Open → select the `StudyVA` folder (the one containing `settings.gradle.kts`).
4. Allow Gradle sync and install any SDK components Android Studio requests.
5. Connect an Android phone with USB debugging enabled, or start an emulator.
6. Press Run. To create an APK: Build → Build Bundle(s) / APK(s) → Build APK(s).
7. Android Studio will show the APK location after a successful build, usually `app/build/outputs/apk/debug/app-debug.apk`.

## Included in this starter
- Study VA home screen and branding text
- Class selector for 8–12, CBSE / UP Board, Hindi / English
- Subject and sample chapter navigation
- Demo MCQ flow
- Student profile and membership information UI
- Admin dashboard preview UI

## Not implemented yet (requires backend / product decisions)
- Real student registration, OTP/password login, account recovery
- Cloud database, per-student progress sync, file/video hosting
- Complete and verified chapter content for all boards/classes
- Production admin authentication and role-based access control
- Real UPI/payment gateway integration, server-side payment verification, subscription renewal
- Push notifications, offline downloads, analytics and backups

## Security and payment notes
The admin screen and membership text in this starter are only a UI preview. Never use a client-only flag or locally stored value to grant admin rights or paid access. A production release must enforce identity, roles, content permissions, subscription expiry and payment verification on a trusted server. Do not place service secrets or payment credentials in the Android app. UPI QR/manual UTR review is not automatic payment confirmation.

## Suggested production backend
Use Firebase Authentication + Firestore + Cloud Storage + Cloud Functions (or an equivalent trusted backend). For payments, integrate a compliant payment provider with server-side webhook verification. Configure your own Firebase project and payment merchant account before enabling these features.

## Build configuration
- Kotlin + Jetpack Compose
- minSdk 23, targetSdk 35, compileSdk 35
- Gradle Android plugin 8.7.3, Kotlin 2.0.21

This environment did not compile or test an APK. Build and test it in Android Studio before distribution.
