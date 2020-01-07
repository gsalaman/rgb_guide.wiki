# RGB Guide --- _**WORK IN PROGRESS**_
So you've got a bunch of RGB lights that you want to control.  Here's "Glenn's Random Thoughts" on what you can do with which pieces of hardware.
## Prequel:  Single LED
* Basic: Digital Out w/Arduino +Resistors
* RGB LED: AnalogWrite + resistors

## Single Strip RGBs
Includes strips and rings

Dual ring as a primer...uses C and an Arduino Uno.  Good libraries via FastLED.

Can also go Adafruit_neopixel library:
  * getPixelColor
  * setPixelColor

Smaller footprint:  use a Tiny.  Have to do the Adafruit_neopixel library to fit in memory...fewer primatives.

Don't have python control (yet) via RPi...

## Matrixes

### Arduino-based
Architecture:  GFX library on top of HW-specific library.
32x32s --> hw connection
Flex matrix

Both have matrix library with primitives for drawing lines, circles, rectangles, text...not great for bitmaps though.

### RPi based
Python libraries.  Better image manipulation.