# Archery IQ — Android project

A single-device starter app for multiple archer profiles, training sessions, arrow-by-arrow scores and optional target/shot photographs. Records are stored locally in SQLite; no account or server is required.

## Build an APK online (phone-friendly workflow)
1. Create a GitHub account or sign in at https://github.com.
2. Create a **new public or private repository** named `ArcheryIQ`.
3. On the repository page choose **Add file → Upload files**.
4. Upload the contents of this ZIP (upload the files and folders inside it, not the ZIP itself). Commit the upload to the `main` branch.
5. Open the **Actions** tab. The workflow named **Build Archery IQ APK** should start automatically.
6. When it finishes successfully, open the run, scroll to **Artifacts**, and download `ArcheryIQ-debug-apk`.
7. Extract the downloaded artifact ZIP on your phone, tap `app-debug.apk`, and approve Android's prompt to allow installation from that browser/files app if asked.

## Local build requirements
Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17, Android SDK Platform 35.

## Current scope and limitations
This is a starter build, not a production-validated coaching system. It includes archer profiles, session creation, score entry and photo attachment. It does not yet perform computer-vision arrow scoring or validated AI form critique. Data is app-private and local; uninstalling/clearing app data can erase it. Export/restore and device testing should be completed before relying on it as the sole archive.
