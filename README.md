# Shorts Player – Updated Android Project

Features:
- YouTube-inspired red play-button app icon and Shorts Player title
- Swipe vertically between videos
- Random button jumps to a random video
- Add individual gallery videos
- Choose a local folder; videos inside it and subfolders are added to the playlist
- Add direct online MP4/HLS video URLs
- Save a currently selected online video to the Android Downloads folder
- Media3 playback controls and repeat

## Build in CodeAssist
1. Extract the ZIP.
2. Open the extracted `ShortsPlayer` folder in CodeAssist.
3. Allow Gradle sync and dependency downloads.
4. Build > Build APK.

## Notes
- This is an independent app with a YouTube-inspired play icon, not an official YouTube app.
- Online download works only for direct downloadable URLs. Some servers block downloads, require login, or use protected streams.
- Normal YouTube watch/Shorts page URLs are not direct video files and cannot be imported or downloaded by this app.
- Folder scanning uses Android's Storage Access Framework and only reads the folder the user selects.

## Build APK online with GitHub Actions (no Android IDE needed)
1. Create a GitHub account and a new **public or private repository**.
2. Upload all files and folders from this project to the repository root (including `.github/workflows/android-apk.yml`).
3. Open the repository's **Actions** tab.
4. Select **Build ShortsPlayer APK** and press **Run workflow** (or push to `main` to start automatically).
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, scroll to **Artifacts**, and download `ShortsPlayer-debug-apk`.
7. Extract the downloaded artifact ZIP. Install `app-debug.apk` on your Android phone.

The workflow uses JDK 17, Android SDK 35, and Gradle to build a debug APK.
Note: A Gradle wrapper (`gradlew`, `gradlew.bat`, and `gradle/wrapper/gradle-wrapper.properties`) must be present in the repository. If missing, generate/add the wrapper using a compatible Gradle installation before running the workflow.
