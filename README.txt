DWR-PRO Android APK build pack

This pack wraps the approved date-wise DWR-PRO HTML app in a Capacitor Android project and uses GitHub Actions to build a debug APK.

Important: This is the approved local-storage app build. Supabase email/password login, cloud sync, and native WhatsApp PDF sharing are NOT yet integrated in this build. Do not treat this as the completed cloud version or publish it to Play Store as a production release.

To build:
1. Upload every file/folder in this pack to the root of your GitHub repository (keep the .github/workflows folder).
2. Open the repository's Actions tab.
3. Select "Build DWR-PRO APK" and tap "Run workflow" if it has not started automatically.
4. When complete, open the workflow run and download the DWR-PRO-APK artifact. Extract the ZIP to get app-debug.apk.
