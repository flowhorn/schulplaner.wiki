# How to run the app

The app uses different flavors. For debugging, please use the `development` flavor.

_There is currently an issue with the apps `build.gradle` file. Change `../../keys/key-release.properties` to `./key-debug.properties` will solve it for you **local**! Please do not stage this change!_

You have to create a .env file inside the app folder, otherwise building the app won't work. Path is /app/.env

1. Run `flutter pub get` in the `app` directory
2. Ensure your device (or an emulator) is connected
3. Run the predefined launch-config `flutter run --flavor=development`