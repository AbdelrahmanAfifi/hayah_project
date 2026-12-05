# HAYAH

Flutter application for the HAYAH blood donation project. The current Team Leader delivery includes the donor eligibility screen and the shared Firebase project setup.

## Run the app

```sh
flutter pub get
flutter run
```

Firebase startup is configured for Android and iOS. The app initializes Firebase in `lib/main.dart`; registered app options are in `lib/firebase_options.dart`.

### Run on Chrome

The Flutter web platform files are in `web/`. Register a Web app under Firebase project `hayah-5a54b`, then pass its web configuration when running the app:

```sh
flutter run -d chrome \
  --dart-define=FIREBASE_API_KEY=<web-api-key> \
  --dart-define=FIREBASE_APP_ID=<web-app-id> \
  --dart-define=FIREBASE_AUTH_DOMAIN=<web-auth-domain>
```

The sender ID, project ID, and storage bucket default to the existing HAYAH project values. Override them with `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_PROJECT_ID`, and `FIREBASE_STORAGE_BUCKET` if the Web app configuration shows different values. Firebase web configuration can be found in Firebase Console > Project settings > General > Your apps > Web app.

## Firebase project

- Project: `HAYAH` (`hayah-5a54b`)
- Authentication: Email/Password provider enabled
- Cloud Firestore: Standard edition, production mode, region `me-central2` (Dammam)
- Cloud Messaging: Firebase Cloud Messaging API (V1) enabled
- Android app ID: `com.example.hayah_project`
- iOS bundle ID: `com.example.hayahProject`

Platform configuration files are stored at `android/app/google-services.json` and `ios/Runner/GoogleService-Info.plist`. They contain Firebase client configuration values. Protect app data with Firebase Authentication and Firestore security rules; these files do not secure database access by themselves.

Firestore was created in production mode, which denies client reads and writes until the team defines and publishes collection rules.

For iOS push delivery, add an Apple Push Notification authentication key in Firebase Project Settings > Cloud Messaging. That credential was not available during this setup.

## Team Leader scope

- `lib/screens/eligibility_screen.dart`: donor eligibility screen (screen 5)
- `lib/main.dart`: app entry point, Arabic locale/theme, and eligibility route
- `lib/firebase_options.dart`: Firebase options for the registered mobile apps

Changes for other screens and feature tasks should be made by their assigned team members.
