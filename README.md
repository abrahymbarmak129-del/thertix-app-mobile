# Thertix Companion (Android)

An Android companion app for the Thertix platform. It reads events, lets you approve or reject pending responses, checks device apps and shared-storage file types, and can raise alerts while its foreground service runs.

## Download and sideload

1. Download [`thertix-app-mobile.zip`](https://github.com/abrahymbarmak129-del/thertix-app-mobile/releases/download/v1.0.1/thertix-app-mobile.zip) and extract it.
2. Inside the extracted `thertix-app-mobile` folder, find the signed APK at `dist/thertix-companion-1.0.0.apk`.
3. Copy the APK to your Android phone and open it. If prompted, allow installs from that file source. Then launch Thertix and allow notifications.

The APK targets Android 6.0 (API 23) or newer. It is sideloaded, not from the Play Store.

## No sign-in

This build opens with no account, no password and no sign-in step. The app
reads and updates the platform with the publishable (public client) key, and
row level security decides what it may read and write. To require a sign-in
again, set `"open_access": false` in the app settings, or change the default in
`Config.java` and rebuild.

## Four tabs

- **Live:** recent events, severity and device details.
- **Decide:** approve or reject pending responses on your platform.
- **Device:** inspect requested sensitive permissions, enabled accessibility/device-admin access, and risky file types exposed in shared storage.
- **Settings:** configure project URL, anon key, table names, alert interval and language.

## Without root

The app can read your platform over HTTPS, write approval decisions, list installed apps and their requested permissions, see enabled accessibility services and device-admin apps, view risky files exposed by Android's media index, and show alerts while running.

It cannot read other apps' private data or traffic, inspect their sandboxes, scan the entire filesystem, tell how a permission is used, receive true push notifications (it polls instead), or block, kill, or quarantine things on the phone. Android may delay polling notifications in power-saving modes. Configure platform row-level security to allow the reads and status updates the app needs.

The archive also contains the source and build instructions. The APK has a debug signing key, so replace it with your own signing key before publishing it for general distribution.
