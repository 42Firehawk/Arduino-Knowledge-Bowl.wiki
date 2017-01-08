One of the pitfalls of using individual Digital Output's for a single LED segment or bulb, is that you burn pin resources very quickly, and they are finite.

The Arduino has an SPI serial communications bus and there are a number of "display" chips that would permit the offloading of output to individual LED's or even LED Segmented Displays.

The MAX 7219 is a popular serial interface display chip. 
[MAX 7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf)

It would allow a more flexible arrangement, with much less hit to Digital IO resources.

An example using readily available websites like [this one](http://tronixstuff.com/2013/10/11/tutorial-arduino-max7219-led-display-driver-ic/) show how to connect the chip to various displays, including the [7 segment](http://www.learningaboutelectronics.com/Articles/Max7219-4-digit-7-segment-LED-display-driver-circuit.php) display. 

