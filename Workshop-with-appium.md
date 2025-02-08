## Workshop with Appium
* Android
* iOS

### List of softwares
* [NodeJS](https://nodejs.org/en)
* [Android studio](https://developer.android.com/studio)
* [Appium Server](https://appium.io/docs/en/latest/quickstart/install/)
* [Appium Inspector](https://github.com/appium/appium-inspector)

## 1. Appium Server with Android app
* Config ANDROID_HOME and JAVA_HOME


### Install appium server
```
$npm install -g appium
$appium -v
2.15.0
```

### List of drivers
```
$appium driver list

✔ Listing available drivers
- xcuitest@4.35.0 [installed (npm)]
- flutter@2.9.2 [installed (npm)]
- uiautomator2@3.10.0 [installed (npm)]
- espresso [not installed]
- mac2 [not installed]
- windows [not installed]
- safari [not installed]
- gecko [not installed]
- chromium [not installed]
```

### Install [UIAutomator2](https://appium.io/docs/en/latest/quickstart/uiauto2-driver/) for Android App
```
$appium driver install uiautomator2
```

### Check Appium :: ready ?
```
$appium driver doctor uiautomator2
```

### Optional tools
* [Bundle tools](https://github.com/google/bundletool/releases/)

```
$npm install -g ffmpeg
$npm install -g mjpeg-consumer
```

### Start Appium server
```
$appium

[Appium] Welcome to Appium v2.15.0 (REV 552db40622bb7a82d9c6d67d2d6bcf3694b47e30)
[Appium] The autodetected Appium home path: /Users/somkiatpuisungnoen/.appium
[Appium] Attempting to load driver xcuitest...
[Appium] Attempting to load driver flutter...
[Appium] Attempting to load driver uiautomator2...
```


## 2. Appium Inspector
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

## 3. Install plugins
* Interceptor
* Wait

```
$appium plugin list

$appium plugin install --source=npm appium-interceptor
$appium plugin install --source=npm appium-wait-plugin
```

## 4. Write test script with Robot framework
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