This library is primarily design to be used with the Arduino IDE and therefore has a simplified setup procedure for that environment.
If you don't use the Arduino IDE, please read [Using the library without Arduino](Using the library without Arduino).

## Install the library

### For Arduino 1.6.x and superior

ArduinoJson is available in Arduino's Library Manager.
You can automatically install it from there.

### For old Arduino IDE version

You needed [download the zip package](https://github.com/bblanchon/ArduinoJson/releases) and extract it to:

    <your Arduino Sketch folder>/libraries/ArduinoJson

Then restart the Arduino IDE.

**NOTE**: There are two packages the standard and the "old-layout". You need to use the "old-layout" for Arduino 1.0.X, Energia and other alternative IDE.

## Run the examples sketches

Click `File` / `Example` / `ArduinoJson`.

![Screen capture of Arduino IDE](http://i.imgur.com/g5UwkVh.png)

## Use the library in your sketches

Just add the following line at the top of your program:

    #include <ArduinoJson.h>

Then follow the instructions:

1. [Decoding JSON](Decoding JSON)
2. [Encoding JSON](Encoding JSON)