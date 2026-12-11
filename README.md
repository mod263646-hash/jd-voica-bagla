name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Build debug APK
        run: |
          FILE=$(find . -name settings.gradle -not -path './.git/*' | head -n 1)
          if [ -z "$FILE" ]; then
            echo "settings.gradle পাওয়া যায়নি। রিপোজিটরিতে এই ফাইলগুলো আছে:"
            find . -not -path './.git/*' -type f | head -n 50
            exit 1
          fi
          DIR=$(dirname "$FILE")
          echo "প্রজেক্ট ফোল্ডার: $DIR"
          cd "$DIR"
          gradle assembleDebug --no-daemon

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: JD-BANGLA-VOICE-apk
          path: '**/build/outputs/apk/debug/*.apk'
