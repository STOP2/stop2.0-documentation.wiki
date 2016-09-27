Lataa Node.js versio 4 tai uudempi.

```bash
# asenna  React Native command line interface
npm install -g react-native-cli
```

Lataa ja asenna Android Studio:
https://developer.android.com/studio/index.html

Avaa Android Studion configure -> SDK Manager -> Launch SDK Manager ja asenna Android SDK Build-tools 23.0.1.

Kloonaa githubista uusin versio. Mene Stop2.0-traveller-client kansion sisälle ja kirjoita komento
```bash
npm install react-native
npm install
```
Avaa projektin android kansio Android Studiolla. Jos tulee virheviesti "failed to find target with hash string 'android-23'", Tools -> Android ja asenna Android 6.0

Vihreä nuoli -> Create Virtual Device