A helpful list of tips if things just aren't quite working right:

**General Tips**

Make sure you've connected the ground pins (odd-numbered pins) from the floppy drive, to the ground pin on the Arduino.

**There are only enough digital pins for 7 drives, how do I connect 8?**

The analog pins on the Arduino Uno can be treated just the same as digital pins numbered 14-19.

**The LED on the drive isn't turning on.**

Make sure you've connected the drive-select pin on the floppy drive, to the pin directly below it.  You'll know when you've found the two pins because the LED will turn on.