# Rabbit R1 Launcher fork

The fork's `main` branch carries the English web assets, Android app shortcuts, and Shakedown side-button support. The original localization was recovered from the customized R1 build based on [upstream revision ad7fbd2](https://github.com/andreaperaltro/rabbit-r1-launcher/commit/ad7fbd299c60242de13299a165362efb4be1a720).

## Update from upstream

```sh
git switch main
git pull --ff-only origin main
git fetch upstream
git switch -c update/launcher
git merge upstream/main
./gradlew assembleDebug assembleRelease
```

Review changes to the English assets, dock, and button service when merging. Check the Shakedown menu entry and Home navigation before replacing the installed launcher.

Build with JDK 17 and Android SDK Platform 34. The debug APK is `app/build/outputs/apk/debug/app-debug.apk`. Keep the same signing key for in-place updates to `dev.andrea.r1launcher`.
