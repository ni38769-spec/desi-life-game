# desi-life-game
Desi Life Android Open World Game
name: Desi Life Android APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Extract game
        run: unzip -q desi_life_android_cloud_build.zip -d .

      - name: Install and build
        working-directory: desi_life_android
        run: |
          npm install
          npm run build
          npx cap add android
          npx cap sync android

      - name: Build APK
        working-directory: desi_life_android/android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: Desi-Life-APK
          path: desi_life_android/android/app/build/outputs/apk/debug/app-debug.apk
