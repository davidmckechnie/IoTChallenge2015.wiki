# Kit Contents!

Many of the parts in the kit are documented (at the product site) with design files available in EagleCad. You can get a copy of this at [CadSoft USA](http://www.cadsoftusa.com/download-eagle/freeware/) and it's handy to have if you're debugging the hardware.

Once you're familiar with the kit, run through the tutorial code to get hands on.

The developer kit has the following parts in it:

**TinyDuino Processor Board**

It's made by TinyCircuits, and the [product page is here](https://www.tiny-circuits.com/tinyduino-processor-board.html). If you have used an Arduino Uno before, it's a lot like that, just smaller. In fact, most example code you can find for the Uno will run without modification.

**The Modem Shield**

This shield has the LoRaWAN stack implemented on it (running is a standalone microprocessor) which handles all the network signalling for you. It operates at around 915 MHz and you interact using UART commands. The shield has its own wiki page, which you should read.

**TinyShield USB**

This shield provides power for the stack (when not running on battery) and USB serial data for programming and local communication. You probably won't use the USB shield once you have your device "complete".  [Product page here](https://www.tiny-circuits.com/tinyshield-usb.html)

**Tiny Ambient Light Sensor**

Use this board to get a reading on the light levels! You'll probably want to make sure this board is at the top of the stack if you use it, to make sure the light sensor isn't obscured by other equipment. [Product page here](https://www.tiny-circuits.com/tiny-shield-ambient-light-sensor.html) and there's sample code in this repo (ambient_light.ino) to get you going.

**