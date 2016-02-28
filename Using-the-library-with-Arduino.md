This library is primarily design to be used with the Arduino IDE and therefore has a simplified setup procedure for that environment.
If you don't use the Arduino IDE, please read [Using the library without Arduino](Using the library without Arduino).

## Install the library

### For Arduino 1.6.x and superior

ArduinoJson is available in Arduino's Library Manager.
You can automatically install it from there.

Note: if ArduinoJson doesn't appear in Libray Manager, or if only old versions are listed, try to delete the local cache. For example, on Windows, you need to delete:

* `%LOCALAPPDATA%\Arduino15\library_index.json`
* `%LOCALAPPDATA%\Arduino15\library_index.json.tmp.gz`

You don't even need to close Arduino, just re-open the library manager.


### For older Arduino IDE

You needed [download the zip package](https://github.com/bblanchon/ArduinoJson/releases) and extract it to:

    <your Arduino Sketch folder>/libraries/ArduinoJson

Then restart the Arduino IDE.

**NOTE**: There are two packages the standard and the "old-layout". You need to use the "old-layout" for Arduino 1.0.X, Energia and other alternative IDE.

### For Visual Micro / Visual Studio 2015 / Atmel Studio

You need the latest version (January 2016 or later) of [Visual Micro](http://www.visualmicro.com) installed for Visual Studio or Atmel Studio.

ArduinoJson has a non-standard library structure so won't compile for older versions of Visual Micro that lack 'Deep Library Search'. For more information [refer to this article] (http://www.visualmicro.com/post/2016/01/14/How-to-improve-compile-times-dramatically.aspx)

## Run the examples sketches

Click `File` / `Example` / `ArduinoJson`.

![Screen capture of Arduino IDE](http://i.imgur.com/g5UwkVh.png)

## Use the library in your sketches

Just add the following line at the top of your program:

    #include <ArduinoJson.h>

Then follow the instructions:

1. [Decoding JSON](Decoding JSON)
2. [Encoding JSON](Encoding JSON)