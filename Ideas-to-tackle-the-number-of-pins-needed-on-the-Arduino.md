One of the pitfalls of using individual Digital Output's for a single LED segment or bulb, is that you burn pin resources very quickly, and they are finite.

The Arduino has an SPI serial communications bus and there are a number of "display" chips that would permit the offloading of output to individual LED's or even LED Segmented Displays.

The MAX 7219 is a popular serial interface display chip. 
[MAX 7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf)

It would allow a more flexible arrangement, with much less hit to Digital IO resources.

