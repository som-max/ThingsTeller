# ThingsTeller

**Look closer. Know more.** ThingsTeller explains objects from a camera photo, with a focus on electronics and their internal components. It uses Firebase AI Logic and Gemini for open-ended image analysis, then saves each signed-in user's result history to Firestore.

Designed and developed by **Soham Khidbide**.

## What’s included

- Responsive, installable web app for Android, iPhone/iPad, Mac, and Windows.
- Email/password sign-in, account creation, and password reset.
- Private saved history, web search, camera capture, and photo upload.
- Open-ended object and component explanations, indicative India price ranges, and related shopping searches. The app does not depend on a fixed object catalog.
- Firebase Hosting and Netlify deployment configuration.
- `mobile/`: the supplied Expo Android/iOS app source.

## Quick preview

Use Node.js 22 or newer, then serve the `public` folder over HTTPS or localhost. For example:

```sh
npx serve public
```

Camera access requires HTTPS, except on localhost.

## Open in Visual Studio Code

Open this folder with **File → Open Folder**, or open `ThingsTeller.code-workspace`. The web app is static and has no build step.

## Firebase project status

ThingsTeller is registered in the supplied Firebase project `visionx-b3189`:

- Hosting site: [`https://thingsteller.web.app`](https://thingsteller.web.app)
- Secondary Firebase Hosting domain: `https://thingsteller.firebaseapp.com`
- Web app: `ThingsTeller`
- Android app ID: `com.sohamkhidbide.thingsteller`
- iOS bundle ID: `com.sohamkhidbide.thingsteller`
- Firestore database: existing `(default)` database in `asia-south1`
- Email/password sign-in: enabled
- Firebase AI Logic: Gemini Developer API enabled, authenticated-user access enforced, App Check enforced
- Web App Check: registered with the project’s Fraud Defense provider

The project is currently on Firebase’s **Spark no-cost plan**. The configured model, `gemini-3.8-flash`, is available through the Gemini Developer API on Spark. ThingsTeller offers email/password sign-in, account creation, and password reset. Phone SMS and member PIN sign-in are not included in the app.

The `public/config.js` file contains the public Firebase web configuration and App Check site key. Firebase web configuration is intended to be visible in a client app. Never add a service-account key, Gemini API key, password, SMS code, or member PIN to it.

## Deploy the web app

The Hosting site has already been created. From this folder, deploy the web files and the private-per-user Firestore rules with:

```sh
firebase deploy --only hosting,firestore:rules --project visionx-b3189
```

The site ID is fixed as `thingsteller`. Firebase provides `thingsteller.web.app` and `thingsteller.firebaseapp.com`. Add a custom domain separately in Firebase Hosting or Netlify; the registrar must provide the domain and DNS access.

## Netlify and GitHub

The included `netlify.toml` publishes `public` with no build command. To deploy through Netlify:

1. Push this folder to a GitHub repository.
2. In Netlify, import that repository and use the detected `netlify.toml` settings.
3. Add the Netlify and custom hostnames to Firebase Authentication’s authorized domains and to the App Check provider’s allowed domains.
4. Deploy Firestore rules separately; Netlify hosts only the web files.

## Sign-in

The web and mobile apps use Firebase email/password authentication. Users can create an account, sign in, and request a password-reset email. Phone SMS and member PIN controls are omitted because those services would add billing-backed setup and usage.

## Native Android and iOS builds

Firebase apps are registered for Android and iOS. Their generated platform configuration files are excluded from this public repository; retrieve them from Firebase Console for your local build. Production App Check also needs Play Integrity registration (including a signing certificate fingerprint and the Play Integrity terms) and Apple App Attest setup. Signed store releases need the relevant developer accounts and signing configuration.

The website is a Progressive Web App and can be installed from a supported browser without a separate executable. The Expo project is a starting point for signed native builds; this repository does not include signed Android or iOS binaries.

## Privacy and estimates

Firebase Authentication handles the sign-in session; ThingsTeller does not write passwords to Firestore. The app saves account email/name and scan result text under that account’s Firebase user ID. Photos are resized in the browser, sent to Firebase AI Logic for identification, and are not written to Firestore. AI descriptions and price ranges are estimates, not live listings or technical certification. Confirm exact specifications and current seller prices before buying or repairing.

## Open source

This project is released under the MIT License. See [`LICENSE`](LICENSE).
