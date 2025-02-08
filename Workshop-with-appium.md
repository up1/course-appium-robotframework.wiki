## Workshop with Appium
* Android
* iOS

## List of softwares
* [NodeJS](https://nodejs.org/en)
* [Android studio](https://developer.android.com/studio)
* [Appium Server](https://github.com/appium/appium-desktop)
* [Appium Inspector](https://github.com/appium/appium-inspector)

## Appium GUI Server
* Config ANDROID_HOME and JAVA_HOME

## Appium Inspector
* [Capability for Devices](https://appium.io/docs/en/writing-running-appium/caps/)
  * Android 
  * iOS

### Example for Android
* Remote Path = '/wd/hub'

```
{
  "platformName": "Android",
  "app": "path to APK file",
  "deviceName": "id/name",
  "automationName": "UiAutomator2"
}
```

List of devices
```
$adb devices
```

## Write test script with Robot framework
* [Install Python 3.x](https://www.python.org/)
* [Robot framework](https://robotframework.org/)
* [Appium Library](https://github.com/serhatbolsu/robotframework-appiumlibrary)

```
$pip install --upgrade robotframework
$pip install --upgrade robotframework-appiumlibrary
```

### [Workshop](https://github.com/up1/course-appium-robotframework/tree/main/workshop)
* Working with AppiumLibrary
  * Open Application
  * Close and Quit application
  * Selector => id, name, accessibility and XPath
  * Waiting for element
* [Robot framework User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)
* Read file and compare data with [OperatingSystem](https://robotframework.org/robotframework/latest/libraries/OperatingSystem.html) and [Build in](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html) library
* [String library](https://robotframework.org/robotframework/latest/libraries/String.html)

## References
* [Miro board](https://miro.com/app/board/uXjVPR5C5Is=/?share_link_id=8967769157)