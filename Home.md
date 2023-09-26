# Workshop Mobile Testing with Appium and Robot framework

## Installation Robot framework and Appium
* [Python 3](https://www.python.org/)

**Appium doctor**
* [Appium doctor](https://github.com/appium/appium/tree/master/packages/doctor)

```
$npm install -g @appium/doctor 

$appium-doctor --android
$appium-doctor --ios
```

**Appium server**
* [Appium server](https://github.com/appium/appium)

```
$npm install -g appium
$appium
```
**Appium inspector**
* [Appium inspector](https://github.com/appium/appium-inspector)

Config for Android
```
{
  "platformName": "Android",
  "appium:app": "/path/to/demo-app/counter.apk",
  "appium:deviceName": "id/name",
  "appium:automationName": "UiAutomator2"
}
```

**Robot framework**
```
$pip install robotframework -U
$robot
[ ERROR ] Expected at least 1 argument, got 0.

Try --help for usage information.
```

**Install appium library**
```
$pip install robotframework-appiumlibrary -U
$pip list
robotframework                 6.1.1
robotframework-appiumlibrary   2.0.0
```

Let's start with testing ..

## Reference websites
* https://mailosaur.com/
* https://github.com/Genymobile/scrcpy
* https://ss64.com/osx/xattr.html
* [การสั่งให้คอมพิวเตอร์เชื่อมต่อ Debugging ผ่าน WiFi](https://akexorcist.dev/adb-debugging-via-wifi/)
* Mock API server
  * https://www.npmjs.com/package/stubby
