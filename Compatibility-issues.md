Despite the effort on writing portable code, there are compatibility issues with a few platform.

## Energia, Stino and other alternative IDEs

Energia is a fork or Arduino IDE for TI devices. It has not been updated for the new Arduino library layout.

Until this gets fix, you need to download the "old-layout" package:

* ~~[ArduinoJson-v5.0.4.zip](https://github.com/bblanchon/ArduinoJson/releases)~~
* [ArduinoJson-v5.0.4-old-layout.zip](https://github.com/bblanchon/ArduinoJson/releases)

For energia, see issues [#43](https://github.com/bblanchon/ArduinoJson/issues/43), [#97](https://github.com/bblanchon/ArduinoJson/issues/97), [#114](https://github.com/bblanchon/ArduinoJson/issues/114) and [#116](https://github.com/bblanchon/ArduinoJson/issues/116)

For Stino, see issues [#74](https://github.com/bblanchon/ArduinoJson/issues/74) and [#139](https://github.com/bblanchon/ArduinoJson/issues/139).

## ESP8266

Are also conserned all board based on ESP8266: Adafruit HUZZAH, SparkFun Thing, etc.

There is a known bug in [Arduino core for ESP8266 WiFi chip](https://github.com/esp8266/Arduino) that has been fixed on [August 25th 2015](https://github.com/esp8266/Arduino/commit/47b7bcbeb5d8640205a4d9c2acd8b3817fd3caaa).

Please make sure you're using a newer version before posting a new issue.
As I'm writing theses lines, **you need to use the "staging" version because the "stable" version is too old**.

See issues [#101](https://github.com/bblanchon/ArduinoJson/issues/101), [#125](https://github.com/bblanchon/ArduinoJson/issues/125) and [#155](https://github.com/bblanchon/ArduinoJson/issues/155).

## Intel Edison

This is a known bug in [Arduino core for Intel Edison](https://github.com/01org/corelibs-edison).
A [pull request](https://github.com/01org/corelibs-edison/pull/18) has been submitted but is still waiting for approval.

Until this gets fixed, just insert the following line in your local `cores/arduino/WString.h`:

    const char * c_str() const { return buffer; }

On Windows, the file is likely to be located here:

```
%APPDATA%\Arduino15\packages\Intel\hardware\i686\1.6.2+1.0\cores\arduino\WString.h
```

See issues [#123](https://github.com/bblanchon/ArduinoJson/issues/123) and [#138](https://github.com/bblanchon/ArduinoJson/issues/138)

## Teensy, and other Arduino compatible boards

Some platforms need some time to initialize the serial port.
In that case, you need to add a `delay(1000)` in the `setup()` function.

See issue [#112](https://github.com/bblanchon/ArduinoJson/issues/112).

## Punch Through Design products, like the Lightblue Bean

The `String` class in Lightblue Bean core for Arduino is [missing all functions for floating point values](https://www.diffchecker.com/0s9u6xy1).

There is a temporary workaround for this issue: on your local copy of ArduinoJson remove the implementation of `String JsonVariant::as<String>()` from `JsonVariant.cpp`

Hopefully [the issue](https://github.com/PunchThrough/PunchThrough-BEAN-Arduino-Firmware/issues/23) will be fix in the core.

See issue [#142](https://github.com/bblanchon/ArduinoJson/issues/142)

## Known problems with Arduino IDE 1.6.6

Arduino IDE 1.6.6 bug [#4075](https://github.com/arduino/Arduino/issues/4075) makes the build fail with the following error:

```
error: 'namespaceArduinoJson' does not name a type
```

You need to roll back to 1.6.5.