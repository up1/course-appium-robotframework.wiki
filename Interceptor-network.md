### Start server
```
$appium server -ka 800 --use-plugins=appium-interceptor
```


### Client connect
```
{
  "platformName": "Android",
  "appium:app": "/Users/somkiatpuisungnoen/data/slide/appium/2025/app-login-debug-mock.apk",
  "appium:deviceName": "emulator-5554",
  "appium:automationName": "UiAutomator2",
  "appium:intercept": true
}
```