_Todo: step by step instructions on how to install the library. Assume the user is totally unfamiliar with Github._

_Todo: Recommend that the user use the most recent versions of Arduino and Teensyduino - we have not tested with older versions._

_Todo: Include setup documentation from the Readme file._

## External Libraries
### FlexIO_t4
Currently, the Teensy 4 driver requires the FlexIO_t4 library written by KurtE. This is not included in the Arduino Library Manager, so you need to do the following:
* Go to the [FlexIO_t4 repository on Github](https://github.com/KurtE/FlexIO_t4). Click the green *Code* button and select "Download ZIP" from the drop-down list.
* In the Arduino IDE, navigate to _Sketch > Include Library > Add .ZIP Library_.
* In the prompt, select the FlexIO_t4 zip file you downloaded. This will extract it to the libraries folder in your sketchbook folder.

In the future, it is planned to include a copy of FlexIO_t4 in the SmartMatrix library so this will no longer be necessary.

### FastLED
Some examples require the FastLED Library. 

_Todo: include a link to the supported version of FastLED._

### AnimatedGIFs
The [AnimatedGIFs Library](https://github.com/pixelmatix/AnimatedGIFs/) can be used to display GIF animations from an SD Card. This library is optional to use the SmartMatrix Library.

_Todo: document how to use built-in SD Card readers for Teensy 3.5/3.6 and 4.1._