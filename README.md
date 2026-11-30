# WordWave Radio for Android — downloads

The Android app for **WordWave Radio / WoordGolf Radio**, Christian radio from Centurion, South Africa
([wordwave.co.za](https://wordwave.co.za)).

**Get the app:** open the [latest release](https://github.com/vincentrathbone-web/WordWave-releases/releases/latest) on
an Android phone (Android 8 or newer), download the `.apk` file and open it. Allow installs from your browser or file
manager if the phone asks.

**Updates:** from version 0.1.4 the app updates itself. It checks this page for a new version every 15 minutes, shows
what's new, and installs it when you tap **Update now**.

This repository only holds the app's releases: each one has the APK and an `update.json` the app reads (version,
download address, checksum and the list of changes). Every APK is signed with the station's own key, and the app only
installs an update that is signed with that same key.
