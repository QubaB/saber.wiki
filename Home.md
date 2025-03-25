My personal version of Saber, it includes changes not accepted in main version which I want. Thanks to [@adil192](https://github.com/adil192) for excelent software.

## My additional features
* take a photo
* crop images
* move selection between pages
* smaller toolbar icons
* Eraser button fix for my Samsung tablet
* fixed storing Nextcloud credentials on Windows
* Sort notes - thanks to code of [@Edgiest05](https://github.com/Edgiest05) 
* Search for notes - thanks to code of [@JonaFleischmann](https://github.com/JonaFleischmann)

**QBSaber-main** branch is my main branch.

# Compile

## compile for Android
```
flutter clean
flutter pub get
flutter build apk
adb install -r build\app\outputs\flutter-apk\app-release.apk
```

## compile for Windows
```
flutter build windows
```
Compiled app is in `build\windows\x64\runner\Release\saber.exe`


# debug Windows

In Android studio simply choose Windows platform.