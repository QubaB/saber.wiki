My personal version of Saber, it includes changes not accepted in main version which I want. Thanks to [@adil192](https://github.com/adil192) for excelent software.

Thanks to [@Edgiest05](https://github.com/Edgiest05) (sort notes) and [@JonaFleischmann](https://github.com/JonaFleischmann) (search for notes) for their code which I used.

**QBSaber-main** branch is my main branch.

# compile Android
```
flutter clean
flutter pub get
flutter build apk
adb install -r build\app\outputs\flutter-apk\app-release.apk
```

# compile Windows
```
flutter build windows
```
Compiled app is in `build\windows\x64\runner\Release\saber.exe`

# debug Windows

[https://docs.flutter.dev/platform-integration/windows/building](https://docs.flutter.dev/platform-integration/windows/building)