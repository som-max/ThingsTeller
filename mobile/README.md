# ThingsTeller for Android and iOS

This Expo app is the native companion to the ThingsTeller web app. It uses Firebase Authentication, Firestore, App Check, and Firebase AI Logic for open-ended image identification. The old fixed 80-object catalog and local detector have been removed.

## Firebase files

Android and iOS apps are registered in the Firebase project used by the web version. Their configuration files are generated for this project; download them from Firebase Console and put them here before building:

- Android: `google-services.json`
- iOS: `GoogleService-Info.plist`

These files are excluded from Git. Production App Check still needs Play Integrity registration for Android (including the signing certificate fingerprint and Play Integrity terms) and Apple App Attest registration for iOS. In development builds, the app uses App Check's debug provider; register the debug token shown in the device logs before using AI Logic.

Email/Password sign-in and Firebase AI Logic are enabled. `App.js` uses the stable `gemini-3.8-flash` model. The project is currently on the Spark plan, so phone SMS sign-in and the member PIN callable are intentionally disabled in this app. Phone verification requires linked billing; member PIN sign-in requires billing, the Cloud Functions API, and a server-side hash secret. The same `PHONE_AUTH_ENABLED` and `MEMBER_PIN_ENABLED` switches in `App.js` must be turned on only after those services are configured.

## Prepare the project

Use Node.js 22.13 or newer. Install packages and align Expo modules with the selected SDK:

```sh
npm install
npx expo install --fix
npx expo prebuild
```

React Native Firebase needs native projects and a development build; Expo Go is not supported for these native modules. To run a device build:

```sh
npm run android
npm run ios
```

## Build install files

Install EAS CLI, sign in to Expo, then build a preview APK for direct Android installation or an iOS build for registered Apple devices:

```sh
npx eas-cli login
npm run build:android -- --profile preview
npm run build:ios -- --profile preview
```

The production Android profile creates an `.aab` for Google Play. App Store distribution needs an Apple Developer account and the required signing setup. The web app/PWA is the Mac and Windows install option; this native project targets Android and iOS.

Builds are not included in the source because signing keys and store accounts belong to the app owner.
