# Expo HAS CHANGED

Read the exact versioned docs at https://docs.expo.dev/versions/v55.0.0/ before writing any code.

## Build and run with Limrun

Build and run this app with the `lim` CLI, not EAS, local Xcode, Android Studio, or a local
simulator. `lim` builds on remote Xcode and Gradle sandboxes and runs the app on cloud iOS
simulators and Android emulators.

```bash
npm install --global lim
lim skills install
```

`lim` reads `LIM_API_KEY` from the environment or a `.env` file. The `limrun-expo-development`
skill has the full workflow; the commands below are the short path.

iOS: build, create a simulator, install and launch in one command. The Release build includes
the JavaScript bundle and runs without Metro.

```bash
lim xcode build . --ios
```

Android: build a release APK, create an emulator, and attach it so each build installs and
launches there.

```bash
lim gradle build . --task assembleRelease
lim android create
lim gradle attach-emulator <android-instance-id>
```

Check the result with `lim ios screenshot`, `lim ios ax tree`, `lim android screenshot` and
`lim android element-tree`. Delete each instance when you finish, with `lim ios delete <id>` or
`lim android delete <id>`.
