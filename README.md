# Matty

Matty is a React Native mobile app built with Expo.

## Prerequisites

- Node.js 18 or newer and npm
- Expo Go for a physical-device preview, or Android Studio with an Android
  emulator for a native Android run

## Install and run

From the repository root:

```sh
npm install
npm start
```

Use the Expo CLI prompts or scan the QR code with Expo Go. To launch on an
Android emulator or run the web version directly:

```sh
npm run android
npm run web
```

To use the web target, first install its Expo-compatible web dependencies, then
export a static web build:

```sh
npx expo install react-native-web react-dom @expo/metro-runtime
npx expo export --platform web
```
