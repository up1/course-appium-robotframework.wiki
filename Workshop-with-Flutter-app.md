# Workshop with Flutter app

## Install [Flutter driver for Appium](https://github.com/appium/appium-flutter-driver)
```
$appium driver install --source=npm appium-flutter-driver
```

## Edit Flutter App

Pubspec.yaml
```
dev_dependencies:
  flutter_driver:
    sdk: flutter
```

Main.dart to enable Flutter driver
```
import 'package:flutter_driver/driver_extension.dart';

void main() {
  
  enableFlutterDriverExtension();

  runApp(DevicePreview(
    enabled: !kReleaseMode,
    builder: (context) => const MyApp(),
  ));
}
```

## Run flutter app
```
$flutter run
```

## Start Dev Tools to inspect UI (Appium Inspector not support !!)
```
$dart devtools
```

## Write test case

```
```

## Start Appium server
```
$appium
```

## Run test
```
$robot demo.robot
```