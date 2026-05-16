# Pdf_Tools Build Setup

## Status: BUILD SUCCESSFUL

## What was done:
1. Cloned repo: https://github.com/Karna14314/Pdf_Tools
2. Android project (Kotlin, AGP 8.9.1, compileSdk 36)
3. Fixed Java SSL (cacerts was broken - regenerated JKS format keystore)
4. Installed Android SDK manually:
   - ANDROID_HOME=/home/user/android-sdk
   - build-tools 35.0.1
   - platforms: android-35, android-36
   - platform-tools
   - SDK licenses created manually
5. Added 4GB swap (needed ~2GB for Kotlin compilation)
6. Built `assembleOpensourceDebug` flavor (no Firebase/ML Kit)

## APK Output:
`/home/user/Pdf_Tools/app/build/outputs/apk/opensource/debug/app-opensource-debug.apk` (53MB)

## Build Command (always use):
```bash
export ANDROID_HOME=/home/user/android-sdk
export ANDROID_SDK_ROOT=/home/user/android-sdk
cd /home/user/Pdf_Tools
./gradlew assembleOpensourceDebug
```

## Notes:
- gradle.properties: daemon=false, parallel=false, Xmx=1536m
- Swap file at /swapfile (4GB) - needed to avoid OOM
- Flavors: playstore (ML Kit OCR), fdroid (Tesseract OCR), opensource (Tesseract, no Firebase)
- Currently building `opensource` flavor only (no proprietary deps)
