# Expo 55 sample

An Expo SDK 55 app (npm, Expo Router, React Native 0.83) that you build and run on
[Limrun](https://limrun.com) cloud devices. You need no Mac, Xcode or Android SDK on your
machine. The `ios/` and `android/` projects are generated during builds and are not committed.

## Setup

Get an API key from [Limrun Console](https://console.limrun.com), then install the `lim` CLI:

```bash
npm install --global lim
export LIM_API_KEY=lim_...
```

## Build and run with Limrun

Run these commands from the repository root.

### iOS

```bash
lim xcode build . --ios
```

This builds the app on a remote Xcode sandbox, creates an iOS simulator, then installs and
launches the app on it. The command prints a URL where you can watch the simulator. The
Release build includes the JavaScript bundle, so the app runs without Metro.

### Android

```bash
lim gradle build . --task assembleRelease
lim android create
lim gradle attach-emulator <android-instance-id>
```

`lim android create` prints the emulator's instance ID. The attach installs and launches the
latest APK, and every later successful build installs the same way.

## Check the app

The app opens on the Home tab, next to an Explore tab. Take a screenshot and read the screen:

```bash
lim ios screenshot ./home.jpg --id <ios-instance-id>
lim ios ax tree --json --id <ios-instance-id>

lim android screenshot ./home.png --id <android-instance-id>
lim android element-tree --json --id <android-instance-id>
```

`lim ios list` and `lim android list` show the instance IDs. Delete the instances when you
finish, with `lim ios delete <ios-instance-id>` and `lim android delete <android-instance-id>`.

## Develop against Metro

The app includes `expo-dev-client`. To load JavaScript from Metro on your machine instead of
rebuilding after each edit, follow
[Develop against Metro](https://docs.limrun.com/frameworks/expo#develop-against-metro).

## Docs

See [Build Expo apps for iOS and Android without a Mac](https://docs.limrun.com/frameworks/expo)
for every build option.
