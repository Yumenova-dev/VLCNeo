# VLC Neo Android app

An Android media-player project using Kotlin, Android Views and LibVLC.

## Build an APK using GitHub Actions (no PC required)

1. Create a GitHub repository (for example, `vlcneo`).
2. Upload the **contents of this folder** to the repository root. Do not upload the outer ZIP as a single file.
3. Make sure `.github/workflows/build.yml` is present in the repository. On a phone, hidden folders may be difficult to upload; if GitHub's web uploader hides `.github`, create the workflow file directly in GitHub using the path `.github/workflows/build.yml` and paste the workflow contents.
4. Open the repository's **Actions** tab. The workflow runs automatically after a push; you can also select **Build VLC Neo APK** and tap **Run workflow**.
5. When the run finishes successfully, open it, scroll to **Artifacts**, and download `VLC-Neo-debug-apk`.
6. Extract the artifact ZIP and install the APK on your Android phone.

## Build configuration

- Java 17
- Gradle 8.9
- Android Gradle Plugin 8.7.3
- compileSdk 35
- LibVLC 3.7.8

This is a starter build and has not been verified on a physical device. It is not affiliated with or endorsed by VideoLAN.
