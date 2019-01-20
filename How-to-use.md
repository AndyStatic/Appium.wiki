1) Download and Install NodeJs from https://nodejs.org/en/download/
2) Download And Install Appium from https://github.com/appium/appium-desktop/releases/tag/v1.10.0 (_appium-desktop-setup-1.10.0.exe_)
3) Open Appium and start server with _127.0.0.1_
4) ANDROID_HOME - AppData\Local\Android\Sdk\ (System variable)
5) cmd - _npm install appium-doctor -g_
6) cmd - _appium-doctor --android_ (This verifies if appium configured correctly, should not have errors)
7) In phone Developer options settings - _Force allow apps on external_ 

How to see your deviceId:
1) cmd - cd to _adb.exe_
2) cmd - _adb devices -l_

To read app elements Ids, take screenshot by AppData\Local\Android\Sdk\tools\bin\uiautomatorviewer