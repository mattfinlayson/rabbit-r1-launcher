# Rabbit R1 Launcher fork

The `matt/r1` branch is based on [upstream revision ad7fbd2](https://github.com/andreaperaltro/rabbit-r1-launcher/commit/ad7fbd299c60242de13299a165362efb4be1a720), which matches the original mini-app hashes on the customized R1. The branch carries over the English web assets, native app shortcuts, and the Shakedown side-button handoff from the installed launcher.

## Update from upstream

```sh
git fetch upstream
git switch -c update/launcher matt/r1
git merge upstream/main
./gradlew assembleDebug
```

Review changes to the English assets, dock, and button service when merging. Check the Shakedown menu entry and Home navigation before replacing the installed launcher.

Build with JDK 17 and Android SDK Platform 34. The debug APK is `app/build/outputs/apk/debug/app-debug.apk`. Keep the same signing key for in-place updates to `dev.andrea.r1launcher`.
